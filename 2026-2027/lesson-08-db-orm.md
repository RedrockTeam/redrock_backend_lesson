# 第八课：Go 数据库句柄、GORM 与上层统一抽象

第七课我们一直在 MySQL 命令行里写 SQL，也搞清楚了表、索引、事务和 WAL 日志在磁盘上到底怎么工作。但真实后端服务里，不可能靠人去终端里手敲 SQL——请求是从浏览器发到你第六课写的 Gin / Hertz / Echo 服务里，再由你的 Go 程序去读写 MySQL 的。

这节课沿着四个递进问题展开，并把前七课埋下的伏笔（进程、网络、句柄、`context`、并发与锁、接口）真正串成一条线：

1. **进程、端口与广义网络**：Go 服务和 MySQL 作为两个独立进程，是怎么靠端口和网络对话的？
2. **句柄与 `context` 全链路**：`*sql.DB` 这个“句柄”到底在管什么？第四课埋下伏笔、第六课没展开讲的 `context.Context` 怎么贯通 HTTP 到数据库？
3. **并发、事务与 Go 的 `database/sql`**：数据库事务和第四课的并发锁是什么关系？用 Go 的 `database/sql` 操作数据库相比裸写/纯命令行有哪些优势，又为什么会演进出 GORM？
4. **上层统一抽象**：怎么把数据库藏在 `interface` 后面，让业务层不被具体框架绑死？

## 第一部分：先回忆一下两个进程——操作系统、端口与网络

### 1. 在操作系统眼里，Go 服务和 MySQL 到底是什么？

第三课我们从硬件和操作系统讲过：每个正在运行的程序都是一个**进程**。在操作系统内核里，一个进程对应一份 **PCB（进程控制块）**，里面挂着它独享的三样核心东西：

- **独立的虚拟地址空间与页表**：Go 进程里的 `0x1000` 和 MySQL 进程里的 `0x1000` 映射到完全不同的物理内存，彼此无法直接读写对方内存；
- **文件描述符表（fd table）**：记录这个进程打开了哪些文件、管道和网络连接（`0/1/2` 是标准输入输出错误，后面的 `fd=3, 4, 5...` 指向内核里的具体对象）；
- **特权级隔离（用户态 vs 内核态）**：你的 Go 代码和 MySQL 查询代码都跑在受限的**用户态**，不能直接操作网卡或把数据塞进另一个进程的内存。想跨进程交换数据，必须发起**系统调用（syscall）**陷入**内核态**，由操作系统内核做中转。

在真实后端框架里，把 Web 服务、数据库、缓存做成独立进程，好处非常直接：一个进程崩了或重启，内核只回收它的地址空间和 `fd`，不会影响其他进程；并且多个 Go 进程、命令行客户端可以同时把请求交给同一个 MySQL 进程处理。

### 2. Socket 与端口：内核怎么把字节流精准递给对应进程？

一台机器（一个 IP）上同时跑着几十个进程。当操作系统内核收到一份 TCP 数据时，怎么知道该放进哪个进程的缓冲区？靠的是 **Socket + 端口（Port，`0 ~ 65535`）**。

在操作系统的实现里，整个连接建立和收发过程是一组非常具体的系统调用：

1. **MySQL 进程启动**：调用 `socket()` 让内核创建一个网络套接字并拿到一个 `fd` → 调用 `bind()` 把这个 socket 绑定到内核协议栈里的 `3306` 端口 → 调用 `listen()` 进入监听状态（同理，你的 Gin 服务绑定在 `8080` 端口）；
2. **Go 进程发起连接**：调用 `socket()` + `connect("127.0.0.1:3306")`，内核自动给 Go 进程分配一个空闲的临时端口（例如 `54321`），完成 TCP 三次握手，并在内核中登记一条唯一的连接四元组；
3. **真正收发一条 SQL 时发生了什么**：

```text
  用户态 (Go 进程, PID 2001)                用户态 (MySQL 进程, PID 1024)
  write(fd=7, "SELECT ...")               read(fd=12, buf) 拿到 SQL
             │                                           ▲
  ───────────┼───────── 系统调用 (syscall) ──────────────┼───────────────
             ▼                                           │
  内核态:  [fd=7 发送缓冲区] ──▶ TCP/IP 协议栈 ──▶ [fd=12 接收缓冲区]
                             按四元组查端口路由:
                     (127.0.0.1:54321 -> 127.0.0.1:3306)
```

- Go 进程调用 `write(fd=7, ...)`，把 SQL 字节从用户态拷贝进内核的**发送缓冲区**；
- 内核 TCP/IP 协议栈根据四元组里的目标端口 `3306`，查到对应的内核 socket 对象，把数据投递进 MySQL 进程的**接收缓冲区**；
- 内核唤醒阻塞在 `read(fd=12, ...)`（或 `epoll_wait`）上的 MySQL 线程，MySQL 把数据拷贝回自己的用户态内存开始解析 SQL。

**端口的本质，就是操作系统内核协议栈用来区分不同进程 socket 的索引编号。**

### 3. 网络不只局限于“前端 ↔ 后端”：进程间通信也是网络

很多人学完第五课会以为“网络”只发生在跨公网的浏览器和服务器之间。其实哪怕 Go 服务和 MySQL 跑在同一台笔记本上（`127.0.0.1:3306`），它们走的是内核里的**本地回环接口（loopback）**——数据包不经过物理网卡，但依然完整走一遍内核 TCP/IP 协议栈，从发送缓冲区拐个弯交进目标进程的接收缓冲区。

为什么数据库不用第三课提过的“共享内存”来和 Go 通信，而偏要走 socket 网络协议？

因为操作系统用 socket + 端口把**“本机进程间通信”**和**“跨机房网络通信”**统一成了同一套接口：开发时填 `127.0.0.1:3306`，上线把 MySQL 迁到独立服务器时，Go 代码一行不用改，只把配置里的 IP 换成 `10.0.0.12:3306` 即可。整个后端世界（Web → DB / Redis / MQ / 微服务）的通信模型，底层全建立在这套统一抽象之上。

## 第二部分：句柄与 `context` 全链路

### 1. 形象化理解“句柄（Handle）”：为什么 `*sql.DB` 不是一条连接？

在前面的课程里，“句柄”这个词其实已经悄悄出现过两次：
- **第二课**：我们说 `slice` 和 `map` 是句柄传递——你传给函数的不是整个底层哈希表，而是一个指向它的轻量入口；
- **第三课**：操作系统里的文件描述符（`fd`）也是句柄——内核不让你直接碰磁盘扇区和网卡寄存器，只给你一个整数编号，你拿着编号向内核提要求。

把“句柄”放到生活里，最贴切的比喻是**餐厅的点餐牌 / 银行的叫号凭证**：

> 你去一家大餐厅吃饭，后厨里有 10 个灶台、5 个厨师、复杂的冷链和食材调度。餐厅绝对不可能让你直接冲进后厨自己开火炒菜——那样场面立刻就乱套了。餐厅给你的是一块轻便的**点餐牌（句柄）**。你想吃什么，通过这块牌子下单就行；至于分配给几号厨师、锅具够不够用、要不要先排队等上一桌炒完，全由后厨基础设施在背后替你调度。

现在把这套比喻对应回 Go 的 `*sql.DB`：
- 如果你的 Gin 服务同时进来 500 个请求，每个请求都像第五课那样自己 `net.Dial` 建一条 TCP 连接、发完 SQL 再关掉，每次都要经历 TCP 三次握手 + MySQL 认证 + 四次挥手，高并发下瞬间就能把 MySQL 的最大连接数（默认往往只有 151）打爆；
- 所以 `sql.Open` 给你的 `*sql.DB` **不是一条物理 TCP 连接，而是管理整个连接池的“总控句柄”**。你的业务代码只管拿着这一个句柄调用 `Query` / `Exec`，背后有多少条空闲连接、满了怎么排队、旧连接什么时候淘汰，全被它封装在底层。

把 `*sql.DB` 的内部结构画出来，里面全是你第四课学过的原语：

```text
  *sql.DB (全局复用一个句柄)
  ├── mu            sync.Mutex            <- 保护池子内部状态
  ├── freeConn      []*driverConn         <- 当前空闲、可直接复用的 TCP 连接列表
  ├── numOpen       int                   <- 已打开的物理连接总数 (<= maxOpen)
  ├── connRequests  map[uint64]chan conn  <- 连接全忙时，排队的 goroutine 在各自的 channel 上阻塞等待
  └── openerCh      chan struct{}         <- 通知后台协程异步建新连接
```

#### 源码展示：Go 标准库 `database/sql/sql.go` 核心节选

下面节选自 Go 标准库 `database/sql/sql.go`（省略了统计字段和边界分支），你可以直接看到第四课的 `sync.Mutex`、`chan`、`select` 和 `ctx.Done()` 是怎么支撑起整个连接池句柄的：

```go
// src/database/sql/sql.go（核心字段节选）
type DB struct {
    connector    driver.Connector
    mu           sync.Mutex                  // 保护下面所有共享状态
    freeConn     []*driverConn               // 空闲连接切片
    connRequests map[uint64]chan connRequest // 连接打满时的等待队列
    nextRequest  uint64
    numOpen      int                         // 当前已打开（含正在建立）的物理连接数
    openerCh     chan struct{}               // 通知后台 connectionOpener 建连
    maxIdleCount int
    maxOpen      int
    maxLifetime  time.Duration
}

// db.conn 核心取连接路径（节选）
func (db *DB) conn(ctx context.Context, strategy connReuseStrategy) (*driverConn, error) {
    db.mu.Lock()
    // 1. 优先从 freeConn 复用空闲连接
    if strategy == cachedOrNewConn && len(db.freeConn) > 0 {
        conn := db.freeConn[0]
        copy(db.freeConn, db.freeConn[1:])
        db.freeConn = db.freeConn[:len(db.freeConn)-1]
        conn.inUse = true
        db.mu.Unlock()
        return conn, nil
    }

    // 2. 连接数已打满：创建 1 缓冲 channel 挂进等待表，然后用 select 同时等连接和超时
    if db.maxOpen > 0 && db.numOpen >= db.maxOpen {
        req := make(chan connRequest, 1)
        reqKey := db.nextRequestKeyLocked()
        db.connRequests[reqKey] = req
        db.mu.Unlock()

        select {
        case <-ctx.Done():
            // 超时或上游取消：从等待表移除自己
            db.mu.Lock()
            delete(db.connRequests, reqKey)
            db.mu.Unlock()
            return nil, ctx.Err()
        case ret, ok := <-req:
            if !ok {
                return nil, errDBClosed
            }
            return ret.conn, ret.err
        }
    }

    // 3. 未打满：占位 numOpen++，解锁后再去执行耗时的 TCP 建连（注意：不持锁做网络 IO！）
    db.numOpen++
    db.mu.Unlock()
    ci, err := db.connector.Connect(ctx)
    // ...
}
```

特别留意最后一步：**`db.mu.Unlock()` 一定写在 `Connect(ctx)` 之前**——这正是第四课强调的“划清临界区，绝不把网络 IO 包进锁里”。

实际初始化连接池句柄的写法如下：

```go
import (
    "database/sql"
    "time"

    _ "github.com/go-sql-driver/mysql" // 匿名导入：只执行 init() 向 database/sql 注册 MySQL 驱动
)

func initDB() (*sql.DB, error) {
    dsn := "root:123456@tcp(127.0.0.1:3306)/school?charset=utf8mb4&parseTime=True&loc=Local"

    // sql.Open 只初始化连接池句柄，还没真正发起 TCP 握手
    db, err := sql.Open("mysql", dsn)
    if err != nil {
        return nil, err
    }

    db.SetMaxOpenConns(25)                  // 最大物理连接数：保护 MySQL 不被撑爆
    db.SetMaxIdleConns(10)                  // 空闲池保留数：避免频繁建连与断连
    db.SetConnMaxLifetime(30 * time.Minute) // 单条连接最长存活时间：必须小于 MySQL 的 wait_timeout
    db.SetConnMaxIdleTime(5 * time.Minute)  // 单条连接连续空闲多久后主动关闭

    // 真正发起一次网络探测，确认账号密码和网络连通
    if err := db.Ping(); err != nil {
        return nil, err
    }
    return db, nil
}
```

> 两个保命习惯：第一，**整个程序全局只创建一个 `*sql.DB` 句柄**，所有 goroutine 共享它；第二，**`ConnMaxLifetime` 要小于 MySQL 的 `wait_timeout`**，防止 MySQL 服务端偷偷断开了闲置连接，Go 连接池不知情把“僵尸连接”发给业务导致随机报 `invalid connection` / `EOF`。

### 2. 从底层原理彻底梳理 `context.Context`（回收第四课伏笔，补齐第六课链路）

第四课我们埋过伏笔：`context.Context` 本质是一个“带超时、能父子传递、能说明取消原因的 `done` channel”。第六课讲 Gin 时没有展开它，现在我们直接打开 Go 标准库 `src/context/context.go` 的底层设计，把它的原理彻底看透——**看懂原理之后，它的所有使用规范都是自然推论，根本不用死记硬背。**

#### （1）接口极其克制：只有 4 个方法

```go
// src/context/context.go
type Context interface {
    Deadline() (deadline time.Time, ok bool) // 截止时间是什么时候
    Done() <-chan struct{}                   // 返回一个只读 channel，取消或超时后会被 close
    Err() error                              // 取消原因：Canceled 或 DeadlineExceeded
    Value(key any) any                       // 沿父链向上查找绑定的元数据
}
```

#### （2）四种底层实现：怎么拼出一棵“取消广播树”？

标准库里所有 `context` 都是下面四个结构体的组合：

1. **`emptyCtx`**（`Background()` / `TODO()`）：最顶层的空节点，永不取消，`Done()` 返回 `nil`；
2. **`valueCtx`**（`WithValue`）：包着一个 `parent Context` 外加一对 `key, val`。调用 `Value(k)` 时，当前节点找不到就顺着 `parent` 指针一路往上找（单向链表）；
3. **`cancelCtx`**（`WithCancel`，**最核心的实现**）：
   ```go
   // src/context/context.go（核心字段与取消逻辑节选）
   type cancelCtx struct {
       Context                        // 指向父节点
       mu       sync.Mutex            // 保护下面几个字段
       done     atomic.Value          // 惰性创建的 chan struct{}（首次调 Done() 才 make）
       children map[canceler]struct{} // 记录挂在自己下面的所有子 cancelCtx
       err      error                 // 首次取消时写入原因
   }

   func (c *cancelCtx) cancel(removeFromParent bool, err error) {
       c.mu.Lock()
       if c.err != nil {
           c.mu.Unlock()
           return // 已经被取消过，直接返回（幂等）
       }
       c.err = err
       // 1. 关闭自己的 done channel —— 回收第四课：close() 瞬间唤醒所有 <-ctx.Done() 的协程！
       d, _ := c.done.Load().(chan struct{})
       if d == nil {
           c.done.Store(closedchan)
       } else {
           close(d)
       }
       // 2. 递归取消挂在 children 里的所有子节点（整棵子树级联取消！）
       for child := range c.children {
           child.cancel(false, err)
       }
       c.children = nil
       c.mu.Unlock()

       // 3. 把自己从父节点的 children map 里摘掉，避免父节点一直攥着自己不释放
       if removeFromParent {
           removeChild(c.Context, c)
       }
   }
   ```
4. **`timerCtx`**（`WithTimeout` / `WithDeadline`）：直接内嵌一个 `*cancelCtx` 外加一个 `*time.Timer`，时间一到，定时器回调就自动执行 `c.cancel(true, DeadlineExceeded)`！

#### （3）从原理直接推出三条工程铁律

看完上面 20 行源码，第四课强调过的使用规范瞬间就说得通了：
- **为什么 `WithTimeout` / `WithCancel` 必须紧跟 `defer cancel()`？** 如果不调用 `cancel()`，即使你的查询 5ms 就结束了，这个子 `timerCtx` 依然挂在父节点的 `children` map 里并且占着内部 `*time.Timer`，直到 2 秒到期或父节点取消才会释放——高并发下直接造成内存和定时器泄漏！
- **为什么取消只能“父 → 子”单向传播，子取消不会影响父？** 因为 `children` map 只记录“父指向子”；子节点调用 `cancel(true, ...)` 只关掉自己的子树并把自己从父的 `children` 摘除，不会去关父节点。
- **为什么不能把 `ctx` 存进全局结构体？** 因为每个请求的 `cancelCtx` 树都有独立的生命周期；存进全局结构体会导致不同请求共用同一个取消树。

#### （4）回到真实链路：HTTP（Gin）→ `database/sql` 全链路怎么工作？

```text
  浏览器 / 客户端（若用户关掉网页，TCP 断开）
        │
        ▼
  [根 cancelCtx]  c.Request.Context()   <── net/http 监听连接断开，自动调用 cancel()
        │         （注意：只传 c.Request.Context()，绝不把 *gin.Context 传进 Service/Repo）
        │  context.WithTimeout(parent, 2*time.Second) -> 挂载一个子 timerCtx 到父的 children 里
        ▼
  [子 timerCtx]   Service / Repository 层
        │
        ├──▶  db.QueryContext(ctx, ...)
        │       ├── 正在连接池排队？ -> 前面源码 db.conn() 的 select 立刻命中 <-ctx.Done()，放弃排队！
        │       └── 正在等 MySQL 返回？ -> 驱动中止等待并释放资源，不再死等慢 SQL！
        │
        └──▶  下节课的 Redis / 下游 HTTP 调用（同样监听这个 ctx.Done()）
```

如果不把 `c.Request.Context()` 透传下去而到处写 `context.Background()`，用户关闭页面或疯狂刷新时，底层的慢 SQL 会继续霸占 25 条连接池里的“幽灵查询”，很快拖垮整个服务。

```go
func (h *StudentHandler) GetStudent(c *gin.Context) {
    // 从 Gin 取出标准库根 ctx，挂载一个 2 秒超时的子 timerCtx
    ctx, cancel := context.WithTimeout(c.Request.Context(), 2*time.Second)
    defer cancel() // 提前返回时立刻停止 Timer 并把自己从父节点 children 中摘除

    stu, err := h.repo.GetByID(ctx, id)
    if err != nil {
        if errors.Is(err, context.DeadlineExceeded) {
            c.JSON(http.StatusGatewayTimeout, gin.H{"error": "查询超时"})
            return
        }
        c.JSON(http.StatusNotFound, gin.H{"error": "student not found"})
        return
    }
    c.JSON(http.StatusOK, stu)
}
```

## 第三部分：用原生 `database/sql` 写 SQL、事务与并发

### 1. 用 `database/sql` 操作第七课的三张表

先用标准库把第七课建好的 `students` 表跑通。记住一个事实：**Go 自己不懂 SQL，它只是把 SQL 和参数按 MySQL 协议编码成字节流发过去，再把返回的行数据拆回 Go 变量。**

```go
type Student struct {
    ID    int64
    Name  string
    Age   int
    Grade string
}

// 增：ExecContext 用于不返回结果集的语句（INSERT / UPDATE / DELETE）
func createStudent(ctx context.Context, db *sql.DB, s *Student) error {
    res, err := db.ExecContext(ctx,
        "INSERT INTO students (name, age, grade) VALUES (?, ?, ?)",
        s.Name, s.Age, s.Grade,
    )
    if err != nil {
        return err
    }
    s.ID, err = res.LastInsertId()
    return err
}

// 查单条：QueryRowContext + Scan
func getStudentByID(ctx context.Context, db *sql.DB, id int64) (*Student, error) {
    var s Student
    err := db.QueryRowContext(ctx,
        "SELECT id, name, age, grade FROM students WHERE id = ?", id,
    ).Scan(&s.ID, &s.Name, &s.Age, &s.Grade)
    if err != nil {
        return nil, err // 查不到时会返回 sql.ErrNoRows
    }
    return &s, nil
}

// 查多条：QueryContext + rows.Next + defer rows.Close
func listStudentsByGrade(ctx context.Context, db *sql.DB, grade string) ([]Student, error) {
    rows, err := db.QueryContext(ctx,
        "SELECT id, name, age, grade FROM students WHERE grade = ?", grade,
    )
    if err != nil {
        return nil, err
    }
    defer rows.Close() // 必须关闭，否则底层连接不会归还连接池，迟早把池子耗光

    var list []Student
    for rows.Next() {
        var s Student
        if err := rows.Scan(&s.ID, &s.Name, &s.Age, &s.Grade); err != nil {
            return nil, err
        }
        list = append(list, s)
    }
    return list, rows.Err()
}
```

#### 为什么 `?` 占位符能从根源防止 SQL 注入？

结合第七课讲的 **SQL 编译流水线**：
- **字符串拼接（危险）**：把用户输入 `' OR '1'='1` 拼进 SQL 文本发给 MySQL，MySQL 在**词法/语法分析阶段**会把这段输入当成 SQL 语法结构解析，直接篡改查询语义。
- **预处理占位符 `?`（Prepared Statement）**：协议层把执行拆成两步——`COM_STMT_PREPARE` 先把模板发给 MySQL 把语法树（AST）定死，`COM_STMT_EXECUTE` 再把参数作为纯数据填进叶子节点。**数据和代码在协议层彻底隔离**，参数里写什么都不可能变成 SQL 指令。

### 2. 把事务和并发真正联系起来

第七课我们认识了事务的 ACID，第四课我们学了 Go 的并发数据竞争和 `sync.Mutex`。现在把两边放在一起看，你会发现**它们面对的是同一个本质问题，只是战场不同**：

想象一个真实并发场景：一门热门选修课只剩最后 **1 个名额**，同一毫秒内有 **100 个 HTTP 请求**（100 个 goroutine）打进你的 Gin 服务来抢课。如果代码写成“先查库存 → 在 Go 里判断 `stock > 0` → 再更新减 1 → 插入选课记录”，却不加事务和锁保护：

```text
  goroutine A（学生甲）                 goroutine B（学生乙）
  1. SELECT stock -> 读到 1
                                        2. SELECT stock -> 也读到 1！
  3. 判断 1 > 0，执行 UPDATE stock=0
                                        4. 判断 1 > 0，也执行 UPDATE stock=0！
  5. INSERT 选课记录成功                 6. INSERT 选课记录也成功 -> 超卖！
```

这和第四课 `n++` 丢更新是不是一模一样？把两边的概念一一对照，整个并发世界观就打通了：

| 维度 | Go 进程内并发（第四课） | 数据库并发访问（第七、八课） |
|---|---|---|
| 并发执行单元 | 多个 `goroutine` | 多个并发数据库连接 / 事务 |
| 经典翻车现象 | `n++` 读-改-写非原子导致计数丢失 | 先查后改导致超卖、丢失更新 |
| 为什么不能只靠 `sync.Mutex`？ | `Mutex` 只保护**当前这一个 Go 进程** | 线上往往有多台 Go 实例（多进程），且可能有运维/其他服务同时写库，必须靠**数据库自己**兜底 |
| 互斥与临界区工具 | `sync.Mutex` 划出临界区 | **事务（`BeginTx`）+ 行级锁**（`SELECT ... FOR UPDATE` 或原子条件更新 `UPDATE ... WHERE stock > 0`） |
| 临界区铁律 | 绝不把网络 IO / 耗时计算包进锁里 | **绝不在事务里调外部 HTTP 接口或做耗时计算**（长事务会一直霸占数据库连接和行锁，把并发退化成串行） |
| 死锁成因 | A 持锁 1 等锁 2，B 持锁 2 等锁 1 | 事务 A 锁行 1 等行 2，事务 B 锁行 2 等行 1（按固定顺序加锁避免） |

#### Go 里的原生事务：为什么必须全程用 `tx`？

MySQL 的事务是绑定在**单条 TCP 连接**上的。`db.BeginTx` 会从连接池里**独占取出一条物理连接**发 `BEGIN`，包成 `*sql.Tx` 交给你；直到 `Commit()` 或 `Rollback()` 才把连接还回池子：

```go
func enrollCourse(ctx context.Context, db *sql.DB, studentID, courseID int64) error {
    tx, err := db.BeginTx(ctx, nil)
    if err != nil {
        return err
    }
    defer tx.Rollback() // Commit 成功后这里的 Rollback 是安全空操作；中途报错 return 时自动兜底回滚

    // 1. 原子扣减名额：利用 InnoDB 行锁 + WHERE stock > 0 防止并发超卖
    res, err := tx.ExecContext(ctx,
        "UPDATE courses SET stock = stock - 1 WHERE id = ? AND stock > 0",
        courseID,
    )
    if err != nil {
        return err
    }
    affected, err := res.RowsAffected()
    if err != nil || affected == 0 {
        return errors.New("课程名额已满")
    }

    // 2. 写入选课记录（必须在同一个 tx 里，保证两步要么全成功、要么全回滚）
    if _, err := tx.ExecContext(ctx,
        "INSERT INTO scores (student_id, course_id, score) VALUES (?, ?, 0)",
        studentID, courseID,
    ); err != nil {
        return err
    }

    return tx.Commit()
}
```

### 3. 对比：Go 的 `database/sql` 相比“纯手写/裸连”有什么优势？又有哪些痛点？

这里分两层看清楚：

#### 第一层：用 Go `database/sql` 相比裸写 TCP / 命令行手写 SQL 的优势

| 能力 | 自己手写底层交互 / 命令行 | Go `database/sql` 标准库 |
|---|---|---|
| 连接管理 | 每次手动建连/断连，极易打爆数据库 | 内置**并发安全连接池**，自动复用、排队与淘汰僵尸连接 |
| 数据库切换 | 绑定特定协议细节 | 靠 `database/sql/driver` 接口统一，换 MySQL / PG / SQLite 业务 API 一致 |
| 安全性 | 容易拼字符串引发 SQL 注入 | 原生支持 `?` 预处理参数绑定，协议层防注入 |
| 超时与取消 | 难以中途打断卡死的查询 | 全线接入 `context.Context`，上游取消立刻释放资源 |
| 类型转换 | 自己解析 MySQL 原始字节流 | 自动完成 SQL 列与 Go 类型（`int64`、`string`、`time.Time`、`sql.NullString`）的编解码 |

#### 第二层：直接用 `database/sql` 手写 SQL 的痛点（引出数据库框架）

原生 `database/sql` 透明、零黑盒、性能无损，但一旦业务增长到 20 张表、每张表 15 个字段，三个工程痛点会非常折磨人：

1. **样板代码极多**：每个查询都要把 15 个字段按顺序手写一遍 `Scan(&a, &b, ...)`，漏一个、错一位就运行时报错；
2. **表结构一改，牵一发动全身**：给 `students` 加一列 `email`，你要全局搜所有 `SELECT ...` 和 `Scan(...)` 逐个补齐；
3. **动态条件很难拼**：列表页如果允许按 `grade`、`min_age`、`keyword` 任意组合筛选，手拼 `WHERE 1=1 AND ...` 和参数切片极易出错。

于是社区在 `database/sql` 之上发展出了各种数据库框架——**复杂度并没有消失，框架替你接管了“结构体 ↔ 数据行”的映射和 SQL 拼装。**

## 第四部分：Go 数据库框架对比与 GORM 底层机制

### 1. 横向对比：Go 里的数据库工具不止 GORM 一种

和第六课横向对比 Gin / Hertz / Echo 一样，Go 生态里操作数据库也有不同抽象层级的选择：

| 工具 | 抽象层级 | 核心机制 | 优点 | 代价 / 适用场景 |
|---|---|---|---|---|
| `database/sql` | 标准库底层 | 手写 SQL + 手动 `Scan` | 零依赖、完全可控、复杂 SQL 最直观 | 样板代码多；适合极简工具或底层封装 |
| `sqlx` | 轻量增强 | 手写 SQL + 反射自动映射到 struct | 保留完整 SQL 控制力，省去 `Scan` | 仍需手写所有 SQL；适合偏爱纯 SQL 的团队 |
| `sqlc` | 编译期代码生成 | 先写 `.sql` 文件，生成强类型 Go 代码 | **编译期检错**、无反射开销、性能接近原生 | 动态条件查询不够灵活；高规范中大型项目很受欢迎 |
| **GORM** | 全功能 ORM | 结构体 tag + 链式 API + 运行时反射拼 SQL | 生态最大、CRUD 极快、自带迁移/钩子/事务 | 运行时反射有少量开销；不懂底层 SQL 容易写出慢查询 |
| `ent` | Schema 驱动 ORM | 用 Go 代码定义 Schema，生成强类型图式代码 | 类型安全极强、关联查询清晰 | 学习曲线较陡、生成代码量大 |

### 2. GORM 内部原理：一条链式调用是怎么变成 SQL 的？

千万别把 GORM 当成黑魔法。把它的执行链路画出来，你会发现它几乎就是**第六课 Gin 中间件链 + 第七课 SQL 编译器**的结合体：

```text
  db.WithContext(ctx).Where("grade = ?", "大一").Order("age DESC").Find(&list)
       │
       ▼  1. 链式收集（Builder 模式）
  Statement { Clauses: [WHERE, ORDER BY, SELECT], Dest: &list }
       │
       ▼  2. 元数据解析（reflect + sync.Map 缓存）
  Schema { Table: "students", Fields: [ID, Name, Age, Grade...] }
       │
       ▼  3. Callbacks 回调链（类似 Gin 的 handlers chain，支持插件与钩子）
  [BeforeQuery Hook] ──▶ [Build SQL Clause] ──▶ [执行查询] ──▶ [Scan 映射回 struct] ──▶ [AfterFind Hook]
       │                                              │
       ▼  4. 方言翻译（Dialector）                     ▼  5. 底层连接池（ConnPool）
  MySQL 方言: SELECT `id`,`name`...              *sql.DB / *sql.Tx 真正发给 MySQL
  PG 方言:    SELECT "id","name"...
```

看懂这张图，三个关键问题就全通了：

1. **GORM 每次查询都要反射解析 tag 吗？**
   不会。GORM 第一次见到 `Student` 类型时，用 Go 的 `reflect` 包把字段名、列名、类型、tag 解析成一份 `schema.Schema` 元数据，缓存在全局 `sync.Map` 里；后续查询直接复用这份元数据。
2. **为什么 GORM 能同时支持 MySQL、PostgreSQL、SQLite？**
   靠 **Dialector（方言接口）**。上层 `Statement` 只记录抽象 `Clause`，拼 SQL 时交给具体方言去翻译（例如 MySQL 用反引号 `` `id` ``、PostgreSQL 用双引号 `"id"`）。
3. **为什么 `db.Where(...)` 不会污染全局 `db`？**
   看 GORM 源码里 `DB` 结构体和 `getInstance()` 的真实写法（核心节选）：

#### 源码展示：GORM `gorm.go` 会话克隆与 `callbacks.go` 回调链节选

```go
// gorm.io/gorm/gorm.go（核心节选）
type DB struct {
    *Config                 // 全局共享配置（Dialector、ConnPool、Logger、Callbacks）
    Error        error      // 本次查询的错误
    RowsAffected int64      // 本次影响的行数
    Statement    *Statement // 本次查询积累的 WHERE/ORDER/LIMIT 等 Clause
    clone        int        // 1 = 每次链式调用先克隆新 Statement；0 = 直接在当前 Statement 上追加
}

func (db *DB) getInstance() *DB {
    if db.clone > 0 {
        tx := &DB{Config: db.Config, Error: db.Error}
        if db.clone == 1 {
            // 全局 db 的 clone 默认为 1：新开一份干净的 Statement，且新 tx.clone = 0
            tx.Statement = &Statement{DB: tx, ConnPool: db.Statement.ConnPool, Context: db.Statement.Context}
        } else {
            // clone == 2（如调用 Session 后）：拷贝已有条件作为新起点
            tx.Statement = db.Statement.clone()
            tx.Statement.DB = tx
        }
        return tx
    }
    // clone == 0：后续链式调用（.Order().Limit()）直接复用同一个 tx 和 Statement
    return db
}
```

正因为全局 `db` 的 `clone == 1`，第一次调 `db.Where(...)` 会克隆出 `clone == 0` 的新 `tx`，并发共享全局 `db` 是安全的；**但如果你把半截查询存进变量 `q := db.Where("grade = ?", "大一")` 再拿 `q` 分别拼两条不同查询，它会走末尾的 `return db`，把两条查询的条件互相污染！** 需要复用基础条件时，必须调用 `q.Session(&gorm.Session{})`。

而最终执行 `Find(&list)` 时，GORM 会像第六课 Gin 遍历 `handlers chain` 一样，顺次执行查询回调链：

```go
// gorm.io/gorm/callbacks.go（核心逻辑节选）
func (p *processor) Execute(db *DB) *DB {
    // 依次执行 Query 回调链：BuildSQL -> Query -> Scan -> AfterFind
    for _, f := range p.fns {
        f(db)
    }
    return db
}
```

### 3. GORM 核心上手

```bash
go get gorm.io/gorm
go get gorm.io/driver/mysql
```

#### 定义模型与初始化（底层依然是 `*sql.DB`）

```go
type Student struct {
    ID        int64     `gorm:"primaryKey;autoIncrement"`
    Name      string    `gorm:"type:varchar(50);not null"`
    Age       int       `gorm:"index"` // 对应第七课的普通索引
    Grade     string    `gorm:"type:varchar(10)"`
    CreatedAt time.Time // GORM 约定：自动填充创建时间
}

func (Student) TableName() string { return "students" }

// 初始化并配置底层连接池
dsn := "root:123456@tcp(127.0.0.1:3306)/school?charset=utf8mb4&parseTime=True&loc=Local"
db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{})
sqlDB, _ := db.DB()
sqlDB.SetMaxOpenConns(25)
sqlDB.SetMaxIdleConns(10)
sqlDB.SetConnMaxLifetime(30 * time.Minute)
_ = db.AutoMigrate(&Student{}) // 开发/教学阶段自动同步表结构
```

#### 常用 CRUD 与自动事务

```go
// 1. 增：创建后 s.ID 自动回填
s := Student{Name: "小明", Age: 18, Grade: "大一"}
err := db.WithContext(ctx).Create(&s).Error

// 2. 查单条（查不到返回 gorm.ErrRecordNotFound）
var one Student
err = db.WithContext(ctx).First(&one, 1).Error

// 3. 链式条件查询（对应第七课 WHERE / ORDER BY / LIMIT / OFFSET）
var list []Student
err = db.WithContext(ctx).
    Select("id", "name", "age"). // 回收第七课习惯：别轻易 SELECT *
    Where("grade = ? AND age >= ?", "大一", 17).
    Order("age DESC").
    Limit(10).
    Offset(0).
    Find(&list).Error

// 4. 改 & 删
err = db.WithContext(ctx).Model(&Student{}).Where("id = ?", 1).Update("age", 19).Error
err = db.WithContext(ctx).Delete(&Student{}, 1).Error

// 5. 自动事务：回调函数返回 nil 自动 COMMIT，返回 error 自动 ROLLBACK
err = db.WithContext(ctx).Transaction(func(tx *gorm.DB) error {
    // 事务内必须全程使用 tx，不能误用外层的 db！
    if err := tx.Create(&Student{Name: "小李", Age: 18, Grade: "大一"}).Error; err != nil {
        return err
    }
    return nil
})
```

### 4. 打破黑盒：用 `Debug()` 对照第七课，避开五个高频坑

开发阶段对不确定的链式查询加上 `db.Debug()`，把生成的真实 SQL 打印出来，必要时丢进 MySQL 执行 `EXPLAIN`（第七课第四部分）。

1. **坑一：结构体 `Updates` 会静默忽略零值**
   ```go
   // 想把年龄改成 0？下面这句不会更新 age！因为 int 零值是 0，GORM 认为“你没填”
   db.Model(&Student{}).Where("id = ?", 1).Updates(Student{Age: 0})

   // 正确做法：改用 map 或 Select 显式指定列
   db.Model(&Student{}).Where("id = ?", 1).Updates(map[string]any{"age": 0})
   ```
2. **坑二：事务闭包里误用外层 `db`**
   - `tx` 独占着那条开启了 `BEGIN` 的物理连接，外层 `db` 会从连接池拿另一条连接执行，完全脱离事务保护。
3. **坑三：循环里查库导致 N+1 查询**
   - 先查出 100 个学生（1 条 SQL），再 `for` 循环给每个学生查一次成绩（100 条 SQL）= 101 次网络往返。正确做法是用第七课的 `JOIN` 或 GORM 的 `Preload`（合并成 `WHERE student_id IN (...)`）。
4. **坑四：用了 GORM 依然可能写出 SQL 注入**
   - `Where("name = ?", name)` 安全，但 `Where("name = '" + name + "'")` 或直接把前端参数塞进 `Order(c.Query("sort"))` 依然会被注入！排序字段必须用白名单校验。
5. **坑五：忘记 `WithContext(ctx)`**
   - 直接调用 `db.First(...)` 会丢失上游 HTTP 请求的超时与取消信号。

## 第五部分：上层统一抽象——为什么别让 Gin 直接调用 GORM

回顾第二课结尾我们留下的那段话：

> 当项目复杂到一定程度时，我们会把项目拆成不同的层。如何做到“改动底层存储，上层业务代码一行不用改”？答案就是**依赖抽象的 `interface` 契约，而不是依赖具体实现**。

### 1. 标准库本身就是这套思想的教科书

为什么你只写 `sql.Open("mysql", ...)` 和 `sql.Open("postgres", ...)`，后面的 `Query`、`Exec`、`BeginTx` 代码一模一样？因为 `database/sql` 定义了一套统一的 `database/sql/driver` 接口：

```text
  你的业务代码 ──▶ database/sql (统一 API)
                        │
                 driver.Driver 接口 (契约)
                        │
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
     mysql 驱动    postgres 驱动   sqlite 驱动
```

上层只认接口，底下换任何数据库驱动，上层完全无感。

### 2. 把这套思想搬进你自己的项目：Repository 模式

还记得第一阶段小项目（`stage1-go-project`）方向一里建议你定义的 `Storage` 接口吗？当时底层是本地 JSON 文件。现在我们在 **HTTP Handler / Service 层** 和 **数据库层** 之间放一个 `interface`：

```go
// repo/student.go —— 定义契约（只描述“能做什么”，不出现任何 gorm 或 sql 字眼）
type StudentRepository interface {
    GetByID(ctx context.Context, id int64) (*Student, error)
    Create(ctx context.Context, s *Student) error
    ListByGrade(ctx context.Context, grade string) ([]Student, error)
}
```

现在你可以写出任意多个实现：

- `MemoryStudentRepo`：底层是第二课的 `map[int64]Student` + 第四课的 `sync.RWMutex`——**用来跑第一课讲的 `go test` 单元测试，完全不需要启动 MySQL！**
- `GORMStudentRepo`：底层包着 `*gorm.DB`——**生产环境真正连 MySQL！**
- `CachedStudentRepo`：底层包着缓存 + `GORMStudentRepo`——**这就是下一课（第九课）要讲的东西！**

看看第六课的 Gin Handler 怎么依赖这个接口：

```go
type StudentHandler struct {
    repo StudentRepository // 依赖接口，而不是 *gorm.DB
}

func (h *StudentHandler) GetStudent(c *gin.Context) {
    id, err := strconv.ParseInt(c.Param("id"), 10, 64)
    if err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid id"})
        return
    }
    ctx, cancel := context.WithTimeout(c.Request.Context(), 2*time.Second)
    defer cancel()

    stu, err := h.repo.GetByID(ctx, id)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{"error": "student not found"})
        return
    }
    c.JSON(http.StatusOK, stu)
}
```

以前你在第二课觉得 `interface` 很抽象，现在能直观看到它的威力：**Handler 只管收 HTTP 请求、返 JSON；数据是存内存、存 JSON 文件、走原生 SQL 还是走 GORM，Handler 根本不关心。**

## 总结

这一课把前七课的零件真正接成了“Go 后端 → 数据库”的完整链路：

1. **进程、端口与广义网络**：进程划定故障、职责与扩展边界，端口负责把网络流量路由到具体进程；哪怕同机通信也走 TCP/IP，换 IP 就能无缝跨机部署；
2. **句柄与 `context` 全链路**：`*sql.DB` 是管理连接池的总控句柄，内部靠 `Mutex + chan + select` 调度连接；标准库 `context.Context` 把 HTTP 请求的超时/取消信号一路透传到数据库层，防止幽灵查询拖垮连接池；
3. **并发、事务与框架取舍**：数据库事务 + 行锁本质上是跨进程/跨机器的并发临界区；`database/sql` 解决了连接池、防注入和类型编解码，GORM 进一步接管了映射与 SQL 拼装，但仍需配合 `Debug()` 打破黑盒；
4. **上层统一抽象**：用 `Repository` 接口隔开业务层与存储层，让替换数据库实现、写单元测试、乃至下一课无侵入加缓存都水到渠成。

### 课后练习

沿用第七课的 `students / courses / scores` 三张表：

- **LV1**：分别用原生 `database/sql` 和 GORM 实现 `StudentRepository` 接口（包含创建、按 ID 查询、按年级分页查询），并用 `Debug()` 打印 GORM 生成的 SQL 与自己手写的 SQL 做对比。
- **LV2**：结合本课“事务与并发”的思路，用 GORM 的 `db.Transaction` 实现“学生选课”接口，接上第六课的 Gin 路由（`POST /api/v1/enroll`）：透传 `c.Request.Context()` 并设置超时，事务内原子扣减课程名额并写入 `scores` 记录，再用 20 个并发 goroutine 同时抢最后一席名额，验证不会超卖。
- **LV3**：再写一个基于内存 `map` + `sync.RWMutex` 的 `MemoryStudentRepo`，在不启动 MySQL 的情况下为你的 Gin Handler 写出能通过 `go test -race ./...` 的单元测试。
