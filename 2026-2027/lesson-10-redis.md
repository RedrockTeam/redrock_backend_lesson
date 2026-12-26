# 第十课：Redis 底层原理、上手与 Go 后端工程实战

第九课我们站在计算机存储体系的高度，用“跨边界双税”和“缓存四象限”推导出了“为什么每一层都需要缓存”以及“Redis 为什么长成单线程内存引擎”。如果说第九课回答的是**“为什么必须这样设计”**，这节课聚焦两件事：

1. **讲透底层原理与直觉**：不用晦涩的大段 C 源码劝退大家，而是用直观的模型和图示，把 Redis 内部的网络事件循环、内存数据结构、缓存一致性与并发原子性原理拆明白；
2. **落地工程写法与选型**：从原理自然推导出“怎么装、怎么选、怎么避坑、怎么接进第八课项目”。课堂上以原理、架构思路和关键骨架为主，文末留出 3 个由浅入深的完整实战案例，方便大家课后亲手敲代码落地。

本课的主线分为六部分：

1. **课前准备与手感破冰**：跨平台下载启动 Redis，5 分钟用命令行建立直觉
2. **核心原理图解**：一条命令怎么在 Redis 里跑完？底层数据结构与过期清理如何运作？
3. **从原理映射到 Go**：`go-redis/v9` 连接池、三大避坑点、五种类型选型与 Pipeline 提速
4. **无侵入接入第八课项目**：Cache-Aside、并发一致性推演与三类线上故障防护
5. **跳出缓存看协同**：为什么必须用 Lua 原子脚本，以及跨机器分布式锁的竞态原理
6. **课后实操案例集**：3 个分阶段任务（排行榜、缓存改造、限流与锁）

---

## 第一部分：各平台安装 Redis 与 5 分钟上手

开始写 Go 代码前，先把 Redis 在本地跑起来（默认监听 `127.0.0.1:6379`）。

### 1. 各平台下载与启动方式

#### 方案 A：Docker 启动（全平台通用，最省心）

只要本机装了 Docker Desktop，无论 macOS、Windows 还是 Linux，一条命令直接跑起标准 Redis 7，且不污染宿主机环境：

```bash
# 后台启动 Redis，映射本地 6379 端口
docker run -d --name my-redis -p 6379:6379 redis:7

# 进入容器内的命令行客户端
docker exec -it my-redis redis-cli
```

#### 方案 B：macOS（Homebrew 原生安装）

```bash
brew install redis

# 作为后台服务启动（开机自启）
brew services start redis

# 平时不需要时可随时停止
brew services stop redis
```

#### 方案 C：Windows（两种方式任选）

Redis 官方不直接提供原生 Windows 安装包，推荐按以下优先级选择：

1. **WSL2 安装（官方推荐，最贴近生产 Linux 环境）**：在 PowerShell 运行 `wsl --install` 装好 Ubuntu 后，在 Ubuntu 终端执行：
   ```bash
   sudo apt update && sudo apt install -y redis-server
   sudo service redis-server start
   ```
2. **原生免安装压缩包（备选，适合电脑没开虚拟化/WSL 的同学）**：前往 GitHub 搜索 `redis-windows/redis-windows` 下载最新 Release 的 `.zip` 压缩包并解压，双击或命令行运行 `redis-server.exe` 启动服务端，再打开 `redis-cli.exe` 连接。（注：社区编译版仅用于本地学习，不要用于生产部署。）

#### 方案 D：Linux（Ubuntu / Debian）

```bash
sudo apt update && sudo apt install -y redis-server

# 启动并设置开机自启
sudo systemctl enable --now redis-server

# 查看运行状态（看到 active (running) 即成功）
sudo systemctl status redis-server
```

#### 统一验收与可视化工具

打开终端输入 `redis-cli ping`（Docker 用户加 `docker exec -it my-redis` 前缀），只要屏幕返回 **`PONG`**，就说明本地 Redis 已经就绪。

> **新手小助手**：如果觉得纯命令行不够直观，推荐顺手装一个免费图形化客户端——**Redis Insight**（官方出品）或 **Another Redis Desktop Manager**，连上 `127.0.0.1:6379` 就能像看文件夹一样直观查看所有 Key、Value 和剩余过期时间。

### 2. 5 分钟命令行建立手感

连上 `redis-cli` 后，不需要死背命令，先敲这三组命令体会 Redis 最核心的三个直觉——**像网络版 Go `map`、自带倒计时过期、原生内置多种数据结构**：

```bash
# 1. String：基础读写、自动过期与原子计数
SET student:1:name "小明"
EXPIRE student:1:name 10      # 设 10 秒过期
TTL student:1:name            # 多敲几次看剩余秒数，归零后返回 -2（已删除）
INCR post:42:views            # 原子 +1，高并发执行也不会算错

# 2. Hash：存结构体对象，支持只改单个字段
HSET student:1 name "小明" age 18 grade "大一"
HINCRBY student:1 age 1       # 只把 age 改成 19，无需重写整条记录

# 3. ZSet：带分数的有序集合，写入即自动排序
ZADD rank:course:10 88 "小明" 95 "小红" 91 "小王"
ZREVRANGE rank:course:10 0 2 WITHSCORES   # 按高分到低分取前 3 名
```

---

## 第二部分：核心原理图解——Redis 内部是怎么转起来的？

体验完命令行，我们承接第九课的宏观结论，掀开引擎盖看清三个最核心的运转机制——看懂之后，后面 Go 里的每一条避坑规则都是自然推论。

### 1. 网络与执行原理：RESP 协议 + 单线程事件循环

当你敲下 `SET student:1 Tom` 并按下回车，数据在网络和 Redis 进程内部经历了两步：

1. **极简文本协议 RESP**：客户端并不是直接发裸字符串，而是按 Redis 约定的极简文本协议 **RESP** 打包进 TCP 连接。`SET student:1 Tom` 在网线上其实就是一行带长度标记的文本：
   ```text
   *3\r\n$3\r\nSET\r\n$9\r\nstudent:1\r\n$3\r\nTom\r\n
   ```
   `*3` 表示共有 3 个参数，`$9` 表示接下来的字符串长 9 个字节。按长度和 `\r\n` 清晰切分，Redis 解析起来几乎零成本，微秒级就能拆完一条命令。
2. **IO 多路复用（`epoll`）+ 单线程事件循环**：
   为什么 Redis 不用“每来一个客户端就开一个线程”？因为成千上万个线程不仅吃内存，还会在抢同一份内存数据时疯狂加锁、做线程切换。Redis 采用 **IO 多路复用**，就像餐厅里一个极其麻利的服务员，不守在某一张桌子旁干等，而是把所有客人的桌子交给操作系统内核（Linux `epoll` / macOS `kqueue`）统一盯着——**哪张桌子举手有数据到了，内核才把对应的 socket 放进事件队列**。

![Redis 单线程 IO 多路复用与事件派发流程](./assets/lesson-10/redis-event-loop.png)

顺着图示从左往右看：所有客户端的建连、读、写请求先汇入内核 **IO 多路复用（`epoll`）**，就绪的事件排进**事件队列**，由**事件派发器**依次交给单线程主循环处理（串联第三课：Go 运行时的 `netpoller` 底层用的也是同一套 `epoll`）。

> **直接推导出的两条工程铁律**：
> - 因为纯内存执行只要几微秒、无锁无切换，单线程也能跑出十万级 QPS；
> - 反过来说，**任何一条耗时长的命令（例如扫全库的 `KEYS *`）都会卡住事件派发器**，让排队的所有客户端一起超时——所以生产环境遍历 Key 必须用分批扫描的 `SCAN`。

### 2. 内存数据结构的四大底层巧思

第九课说过，MySQL 的 B+ 树是为了迁就磁盘 16KB 页，而 Redis 的数据全在内存里，因此底层围绕**省内存、对 CPU Cache 友好、不阻塞单线程**做了四项核心设计：

#### （1）SDS（动态字符串）：为什么不用 C 原生字符串？

C 语言字符串以 `\0` 结尾，每次算长度都要从头数一遍（$O(N)$），而且存不了包含 `\0` 的图片或压缩字节。Redis 给每个字符串前面贴了一张“小标签”，直接记录**已用长度 `len`** 和**预留空间 `alloc`**（几乎和你在第二课学的 Go `slice` 头部一模一样）：

- 查长度只需 $O(1)$ 直接读标签；
- 追加内容时优先用预留空间，减少频繁向系统重新申请内存；
- 靠长度判断结尾而不是 `\0`，因此可以安全存放任意二进制数据。

#### （2）全局哈希表与渐进式 Rehash：扩容为什么不卡顿？

Redis 整个键值空间底层是一张大哈希表。当存了上百万个 Key、哈希表装满需要扩容翻倍时，如果在单线程里一口气把百万条数据全搬到新表，整个服务会被卡死好几秒。

Redis 的解法叫**渐进式 Rehash（化整为零）**：

1. 扩容时同时保留**旧表**和**新表**两张哈希表，并用一个下标记录搬运进度；
2. 之后每来一次客户端的增删改查请求，Redis 除了完成本次请求，顺手只从旧表里搬运 **1 个桶**到新表（查数据时先查旧表再查新表，写新数据直接写新表）；
3. 后台定时任务空闲时也会帮忙搬一点。搬完后释放旧表，把几秒钟的卡顿平摊到了成千上万次微秒级请求里，用户完全无感知。

#### （3）跳表（SkipList）：ZSet 排行榜为什么又快又简单？

普通有序链表查找一个分数要从头挨个往后找（$O(N)$）。跳表的思想就像给普通马路架上几层“高架桥”：在底层有序链表的上方，随机抽出几层稀疏的**快车道指针**。

![跳表的多层快车道索引结构](./assets/lesson-10/skiplist.png)

看图中的查找路径：假设要从 `head` 找节点 `9`，不用从 `1` 挨个走到 `9`，而是从高层快车道直接跳到 `6`，再落下一层一步跳到 `9`，查找和范围查询的复杂度直接降到 $O(\log N)$。同时，跳表每条跨层指针上还顺手记着**跨度（span，跨过了几个底层节点）**——查到目标节点时把沿途跨度加起来，瞬间就能算出学生的实时排名（`ZREVRANK`）。

#### （4）小对象自适应紧凑编码：迎合 CPU Cache

当你往一个 Hash 里只塞了 3 个字段时，Redis 不会傻傻地为它分配一整张带大量指针的哈希表，而是把键值对紧挨着塞进一块**连续内存（如 `listpack`）**里。这直接呼应了第九课的**空间局部性**——既省掉大量指针内存，CPU 一次加载 64B 缓存行就能顺手把整个对象带进缓存；只有当元素变多或单值变大时，Redis 才自动无缝升级成标准哈希表或跳表。

### 3. 过期删除与内存淘汰的底层动作

如果 Redis 里有 100 万个带 TTL 的 Key，给每个 Key 开一个定时器会拖垮单线程 CPU。Redis 采用**惰性删除（用时检查）+ 定期抽查（默认每秒 10 次随机抽查并严控耗时上限）**双管齐下；当内存涨到配置上限 `maxmemory` 时，再触发淘汰策略（纯缓存场景最常用近似 `allkeys-lru`——随机采样一小批 Key 淘汰最久未用的，用极低成本逼近严格 LRU）。

---

## 第三部分：从原理映射到 Go——`go-redis/v9` 连接池、选型与 Pipeline

看懂了上面的运转机制，Go 里的每一步写法和规范就都有了明确依据。

### 1. 复用第八课心智：`*redis.Client` 是连接池句柄

安装官方驱动（注意路径是 `v9`，旧教程的 `v8` 已过时）：

```bash
go get github.com/redis/go-redis/v9
```

和第八课的 `*sql.DB` 完全一样，**`*redis.Client` 不是一条单薄的 TCP 连接，而是一个并发安全的连接池句柄**。整个后端程序启动时初始化一次，全局注入给各个 Handler 和 Service 复用即可，并且每次调用都把上游的 `ctx` 透传进去控制超时：

```go
func InitRedis() (*redis.Client, error) {
	rdb := redis.NewClient(&redis.Options{
		Addr:         "127.0.0.1:6379",
		PoolSize:     20,              // 连接池最大连接数，类比 MaxOpenConns
		DialTimeout:  2 * time.Second, // TCP 建连超时
		ReadTimeout:  1 * time.Second, // 单次读命令超时
		WriteTimeout: 1 * time.Second, // 单次写命令超时
	})

	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()
	if err := rdb.Ping(ctx).Err(); err != nil {
		return nil, err
	}
	return rdb, nil
}
```

### 2. 新手最常踩的 3 个坑

1. **命令结尾必须接 `.Err()` 或 `.Result()`**：`rdb.Set(...)` 返回的是命令结果对象，不调用 `.Err()` 就拿不到错误，不调用 `.Result()` 就拿不到返回值。
2. **区分 `redis.Nil` 与服务故障**：查不到 Key 时，`rdb.Get` 返回哨兵错误 `redis.Nil`（完全对应第八课的 `sql.ErrNoRows`）。用 `errors.Is(err, redis.Nil)` 识别“缓存未命中”；其他错误（超时、连接拒绝）才是 Redis 挂了。
3. **三条工程铁律**：
   - Key 用冒号分层命名：`业务:实体:ID`（如 `student:1`、`rank:course:10`）；
   - 缓存类 Key 必须设 TTL（传 `0` 代表永不过期，时间久了会撑爆内存）；
   - 生产环境严禁调用 `Keys("*")`（单线程扫全库会卡死所有请求），遍历必须用分批迭代的 `Scan`。

### 3. 五大数据类型选型速查与 Go 代码实战

选对内置类型，就能把“改单字段、去重、排序”直接留在 Redis 内存里完成，省掉“整包拉回 Go → 反序列化 → 修改 → 写回”的网络搬运税与语义重构税：

| 数据类型 | 底层结构与特点 | 典型 Go 后端场景 | 常用 `go-redis` 方法 |
| --- | --- | --- | --- |
| **String** | SDS 动态字符串，支持原子计数 | 缓存整条 JSON、登录 Token、限流计数 | `Set` / `Get` / `Incr` |
| **Hash** | `listpack` / 哈希表，类似 `map[string]string` | 存结构化对象，支持单独改写某一字段 | `HSet` / `HGet` / `HIncrBy` / `HGetAll` |
| **List** | `listpack` 双向链表 | 最新动态流、轻量级异步任务队列 | `LPush` / `RPop` / `LRange` |
| **Set** | 整数集合 / 哈希表，自动去重 | 点赞/选课去重、共同好友（集合交集） | `SAdd` / `SIsMember` / `SInter` |
| **ZSet** | `listpack` / 跳表 + 哈希表，按 `score` 排序 | 课程成绩排行榜、热榜 | `ZAdd` / `ZRevRangeWithScores` / `ZRevRank` |

前四种类型的常规 Go 写法非常直观（基本和命令行一一对应）：

```go
// 1. String：存缓存、设 30 分钟过期、原子计数
_ = rdb.Set(ctx, "auth:token:u1001", "jwt_payload", 30*time.Minute).Err()
token, err := rdb.Get(ctx, "auth:token:u1001").Result()
views, _ := rdb.Incr(ctx, "post:42:views").Result()

// 2. Hash：存对象并单独更新某一个字段
_ = rdb.HSet(ctx, "student:1", "name", "小明", "age", 18).Err()
_ = rdb.HIncrBy(ctx, "student:1", "age", 1).Err()
fields, _ := rdb.HGetAll(ctx, "student:1").Result() // 返回 map[string]string

// 3. List：头部推入最新动态，取最新 10 条
_ = rdb.LPush(ctx, "feed:latest", "post:101", "post:102").Err()
recent, _ := rdb.LRange(ctx, "feed:latest", 0, 9).Result()

// 4. Set：天然去重，O(1) 判断是否已点赞
_ = rdb.SAdd(ctx, "post:42:likes", "u1001", "u1002", "u1001").Err()
liked, _ := rdb.SIsMember(ctx, "post:42:likes", "u1001").Result()
```

再看一个完整的 **ZSet 成绩排行榜**封装（封装成独立的 Service 结构体，可直接注入到 Gin Handler 里调用）：

```go
type RankService struct {
	rdb *redis.Client
}

// 写入或更新学生成绩
func (s *RankService) SetScore(ctx context.Context, courseID int64, studentName string, score float64) error {
	key := fmt.Sprintf("rank:course:%d", courseID)
	return s.rdb.ZAdd(ctx, key, redis.Z{
		Score:  score,
		Member: studentName,
	}).Err()
}

// 获取前 N 名（高分在前）
func (s *RankService) TopN(ctx context.Context, courseID int64, n int64) ([]redis.Z, error) {
	key := fmt.Sprintf("rank:course:%d", courseID)
	return s.rdb.ZRevRangeWithScores(ctx, key, 0, n-1).Result()
}

// 查询实时名次（返回从 1 开始的名次）
func (s *RankService) GetRank(ctx context.Context, courseID int64, studentName string) (int64, error) {
	key := fmt.Sprintf("rank:course:%d", courseID)
	rank, err := s.rdb.ZRevRank(ctx, key, studentName).Result()
	if err != nil {
		return 0, err // 没上榜时 err 为 redis.Nil
	}
	return rank + 1, nil
}
```

### 4. Pipeline（管道）：从 RESP 协议推导出的批量提速

回忆第九课的“物理搬运税”：Redis 内存执行单条命令只要几微秒，但一次局域网 TCP 往返（RTT）约需 0.5 毫秒。如果循环逐条发 100 条互不依赖的命令，99% 的时间都耗在了网络来回跑腿上。

利用 TCP 全双工和 RESP 协议天然的 `\r\n` 边界分隔，**Pipeline** 把多条命令打包进一次网络发送，再一次性读回所有结果，把多次 RTT 压成 1 次：

![逐条 Ping-pong 与 Pipeline 批量管道对比](./assets/lesson-10/pipeline.png)

注意看左右两侧斜线的疏密：左侧每次发完必须干等 `pong` 回来才能发下一条；右侧一口气把多条命令连续塞进网络管道，整体等待时间大幅缩减。在 Go 里只需 4 行：

```go
pipe := rdb.Pipeline()
pipe.Set(ctx, "course:10:name", "Go 后端开发", 10*time.Minute)
pipe.Incr(ctx, "stats:course_init")
_, err := pipe.Exec(ctx) // 调用 Exec 才会真正打包发往 Redis
```

---

## 第四部分：无侵入接入第八课项目——设计原理与三类故障

这部分把缓存层和第八课的 `StudentRepository` 接起来，重点讲透**怎么优雅接入**以及**线上会遇到哪些坑**（完整代码落地放在第六部分的案例二）。

### 1. 架构手法：用装饰器套壳第八课的 `StudentRepository`

第八课我们刻意把 MySQL 藏在了 `StudentRepository` 接口背后：

```go
type StudentRepository interface {
	GetByID(ctx context.Context, id int64) (*Student, error)
	Create(ctx context.Context, s *Student) error
	ListByGrade(ctx context.Context, grade string) ([]Student, error)
	UpdateAge(ctx context.Context, id int64, age int) error // 本课新增，用于演示更新时如何处理缓存
}
```

现在加缓存不需要去改 Gin Handler，也不需要改 `GORMStudentRepo`——只需新建一个同样实现 `StudentRepository` 接口的 `CachedStudentRepo`，内部组合一个 `next StudentRepository` 和一个 `*redis.Client`：

- 外部调用方（Gin Handler）只认接口，完全感知不到缓存层的存在；
- `CachedStudentRepo` 负责查删缓存，未命中或写操作时再委托给里面的 `next`（MySQL）。

### 2. V1 基础版：Cache-Aside 读写与并发一致性推演

后端最通用的缓存读写策略叫 **Cache-Aside（旁路缓存）**：

1. **读路径（三步 + 降级底线）**：
   - 先用 `student:<id>` 查 Redis，命中则直接反序列化返回；
   - 若返回 `redis.Nil`（未命中），再去查 MySQL，拿到结果后序列化写回 Redis 并设上 TTL；
   - **降级底线**：如果查 Redis 时报网络超时或断连，只打日志告警，继续放行去查 MySQL——**绝不能让缓存挂掉把主业务一起带崩**。

```go
type CachedStudentRepo struct {
	next StudentRepository // 里面包着第八课的 GORMStudentRepo
	rdb  *redis.Client
	ttl  time.Duration
}

func studentCacheKey(id int64) string {
	return fmt.Sprintf("student:%d", id)
}

func (r *CachedStudentRepo) GetByID(ctx context.Context, id int64) (*Student, error) {
	key := studentCacheKey(id)

	// 1. 先查 Redis
	raw, err := r.rdb.Get(ctx, key).Bytes()
	if err == nil {
		var stu Student
		if jsonErr := json.Unmarshal(raw, &stu); jsonErr == nil {
			return &stu, nil // 缓存命中，直接返回
		}
	} else if !errors.Is(err, redis.Nil) {
		// Redis 挂了或超时：只打日志，继续往下查 MySQL（缓存降级，不能拖垮主流程）
		log.Printf("redis get %s failed, fallback to db: %v", key, err)
	}

	// 2. 缓存未命中：回源查 MySQL
	stu, err := r.next.GetByID(ctx, id)
	if err != nil {
		return nil, err
	}

	// 3. 把结果写回 Redis（写缓存失败也不影响本次查询返回）
	if data, mErr := json.Marshal(stu); mErr == nil {
		_ = r.rdb.Set(ctx, key, data, r.ttl).Err()
	}
	return stu, nil
}
```

2. **写路径（为什么必须“先更新 MySQL，再删除缓存”？）**：
   - **为什么“删缓存”而不是“更新缓存”？** 写多读少时更新缓存全是白忙活；而且两个并发写请求 A、B 可能在 MySQL 顺序是先 A 后 B，写缓存时因网络抖动倒挂成先 B 后 A，导致缓存里永久残留旧值。直接删掉、等下次有人读再按需回填最稳妥。
   - **为什么不能“先删缓存，再更 MySQL”？** 高并发下会产生经典的脏数据覆盖：
     1. 写请求 A 先删掉了 Redis 里的 `student:1`；
     2. A 还没来得及改 MySQL，读请求 B 进来了，查 Redis 未命中；
     3. 读请求 B 去查 MySQL 拿到**旧数据（age=18）**，顺手回填进 Redis；
     4. 写请求 A 这才把 MySQL 改成 `age=19`——结果数据库是 19，缓存里却一直躺着错误的 18。
   - 换成**先更 DB，再删缓存**，脏数据窗口被压到极小，再配合 TTL 过期兜底即可满足绝大多数业务场景：

```go
func (r *CachedStudentRepo) UpdateAge(ctx context.Context, id int64, age int) error {
	// 1. 先更新权威数据源 MySQL
	if err := r.next.UpdateAge(ctx, id, age); err != nil {
		return err
	}
	// 2. 再删除对应的缓存 Key
	if err := r.rdb.Del(ctx, studentCacheKey(id)).Err(); err != nil {
		log.Printf("redis del %s failed: %v", studentCacheKey(id), err)
	}
	return nil
}
```

### 3. V2 防护升级：线上三大故障的原理与加固代码

| 故障类型 | 触发场景（人话理解） | 为什么会打垮 MySQL | 工程防护核心思路 |
| --- | --- | --- | --- |
| **缓存穿透** | 恶意请求反复查根本不存在的 ID（如 `id = -1`） | 缓存没有 → DB 也没有 → 永不回填 → 每次直穿 DB | 1. 入口参数校验（拦截非法 ID）<br>2. DB 查不到时，也在 Redis 存一个短命的**空值标记**（如 30 秒）<br>3. 超大规模场景前置**布隆过滤器**拦截不存在的 Key |
| **缓存雪崩** | 大批 Key 同时设了相同 TTL，到点集体过期 | 成千上万个热点同一秒失效，全量流量砸向 DB | 1. 给基础 TTL 加上**随机抖动**（如 `+ 0~60 秒`）打散过期时间<br>2. Redis 部署高可用集群，配合服务限流降级 |
| **缓存击穿** | 某一个超级热点 Key 刚过期，瞬间几百人同时来查 | 几百个 goroutine 同时未命中，齐刷刷查同一行 DB | 用 `golang.org/x/sync/singleflight` 在进程内合并同 Key 并发请求，只放 1 个协程回源查库 |

把其中两个核心工具的底层原理用两句话点透：

#### （1）布隆过滤器（Bloom Filter）防穿透原理

如果恶意请求每次都换不同的随机负数 ID，缓存空值也会撑爆内存。**布隆过滤器**用一个极小的二进制**位数组**（初始全为 `0`）配合几个哈希函数，预先登记所有合法 ID：

![布隆过滤器位数组与多哈希映射原理](./assets/lesson-10/bloom-filter.png)

看图底部的核心结论非常精炼：
- 写入合法 ID 时，经 3 个哈希函数算出 3 个位置，全部置为 `1`；
- 查询某个 ID 时，同样算这 3 个位置：**只要有任何一位是 `0`，这个 ID 100% 不存在，直接拦截在门外**；如果全是 `1`，则大概率存在（因哈希碰撞存在极低误判率），放行继续查缓存或 DB。用几 MB 内存就能挡住千万级不存在 ID 的穿透攻击。

#### （2）`singleflight` 防击穿原理与 V2 加固版代码

`singleflight` 底层其实只用了第二课的 `map` 和第四课的 `sync.Mutex` + `sync.WaitGroup`：它在进程内像一个“门卫”，登记正在查库的 `key`。同一瞬间 500 个协程来查 `student:1`，门卫只放第 1 个协程进去查 MySQL，其余 499 个协程在 `WaitGroup` 上原地排队；等第 1 个协程查完返回，门卫把结果同时分发给这 499 个协程并删掉登记。

安装扩展包 `go get golang.org/x/sync`，把三处加固补进刚才的 V1 代码，就得到了可直接上线的 **V2 加固版**：

```go
import (
	"math/rand/v2"
	"golang.org/x/sync/singleflight"
)

const emptyMarker = "__EMPTY__"

type CachedStudentRepo struct {
	next StudentRepository
	rdb  *redis.Client
	ttl  time.Duration
	sf   singleflight.Group // 【升级3】合并同 Key 并发回源
}

func (r *CachedStudentRepo) jitterTTL() time.Duration {
	// 【升级2】基础 TTL + 0~60 秒随机抖动，防止雪崩
	return r.ttl + time.Duration(rand.IntN(60))*time.Second
}

func (r *CachedStudentRepo) GetByID(ctx context.Context, id int64) (*Student, error) {
	key := studentCacheKey(id)

	// 1. 先查 Redis
	raw, err := r.rdb.Get(ctx, key).Bytes()
	if err == nil {
		// 【升级1】命中空值标记，直接返回未找到，挡住穿透流量
		if string(raw) == emptyMarker {
			return nil, gorm.ErrRecordNotFound
		}
		var stu Student
		if jsonErr := json.Unmarshal(raw, &stu); jsonErr == nil {
			return &stu, nil
		}
	} else if !errors.Is(err, redis.Nil) {
		log.Printf("redis get %s failed, fallback to db: %v", key, err)
	}

	// 2. 【升级3】用 singleflight 挡住热点 Key 击穿：同 key 并发只放 1 次查库
	v, err, _ := r.sf.Do(key, func() (any, error) {
		stu, dbErr := r.next.GetByID(ctx, id)
		if errors.Is(dbErr, gorm.ErrRecordNotFound) {
			// 【升级1】数据库真没有：缓存 30 秒空标记
			_ = r.rdb.Set(ctx, key, emptyMarker, 30*time.Second).Err()
			return nil, dbErr
		}
		if dbErr != nil {
			return nil, dbErr
		}
		if data, mErr := json.Marshal(stu); mErr == nil {
			// 【升级2】写入时使用带随机抖动的 TTL
			_ = r.rdb.Set(ctx, key, data, r.jitterTTL()).Err()
		}
		return stu, nil
	})
	if err != nil {
		return nil, err
	}
	return v.(*Student), nil
}
```

---

## 第五部分：跳出缓存看协同——Lua 原子原理、限流与分布式锁

利用第二部分讲过的**单线程串行执行**特性，Redis 还能承担跨多台 Go 服务实例的并发协同。

### 1. 为什么必须用 Lua？——“先读后写”的原子性缺口

Redis 单条命令是原子的，但真实业务经常需要**两步组合**。比如串联第六课 Gin 中间件做接口限流（限制每 IP 每 60 秒最多请求 10 次）：

1. 第 1 步：`INCR ratelimit:ip` 给计数加 1；
2. 第 2 步：如果返回 `1`，再发 `EXPIRE ratelimit:ip 60` 设置过期时间；超过 10 次返回 `429 Too Many Requests`。

**竞态漏洞在哪？** 这两条命令要分两次走网络发给 Redis。万一第 1 步刚把计数加到 1，Go 进程突然崩溃重启，第 2 步 `EXPIRE` 没发出去，这个 Key 就成了永不过期的僵尸 Key，该用户会被永久拉黑。

**Lua 脚本的原理**：Redis 内部嵌入了一个极轻巧的 Lua 解释器。当你把这两步写成一段 5 行 Lua 发给 Redis 时，**单线程事件循环会把整段脚本当作一条不可分割的原子指令一口气执行完**，期间绝不会插进其他客户端的任何命令，同时还把两次网络往返压成了 1 次。

不需要专门学 Lua，看懂这 5 行就能上手：

```lua
-- KEYS[1] 是传入的第 1 个 Redis Key（注意 Lua 数组下标从 1 开始）
-- ARGV[1] 是传入的第 1 个普通参数（例如窗口秒数 60）
local current = redis.call("INCR", KEYS[1])
if current == 1 then
    redis.call("EXPIRE", KEYS[1], ARGV[1])
end
return current
```

在 Go 里用 `script := redis.NewScript(...)` 声明为包级变量，每次调用 `script.Run(ctx, rdb, []string{key}, 60)` 即可。`go-redis` 底层会自动计算脚本的 SHA1 摘要，优先发极轻量的 `EVALSHA` 命令，不必每次重复传输脚本文本。

完整的 Gin IP 限流中间件实现如下：

```go
// 包级声明一次，go-redis 会自动缓存脚本摘要，不会每次重复传输源码
var rateLimitScript = redis.NewScript(`
local current = redis.call("INCR", KEYS[1])
if current == 1 then
	redis.call("EXPIRE", KEYS[1], ARGV[1])
end
return current
`)

func RateLimitMiddleware(rdb *redis.Client, limit int64, windowSec int) gin.HandlerFunc {
	return func(c *gin.Context) {
		key := "ratelimit:" + c.ClientIP()
		count, err := rateLimitScript.Run(c.Request.Context(), rdb, []string{key}, windowSec).Int64()
		if err != nil {
			// Redis 异常时放行并记日志（fail-open），避免限流组件故障导致业务不可用
			log.Printf("rate limit redis error: %v", err)
			c.Next()
			return
		}
		if count > limit {
			c.AbortWithStatusJSON(http.StatusTooManyRequests, gin.H{
				"error": "请求过于频繁，请稍后再试",
			})
			return
		}
		c.Next()
	}
}
```

挂载到第六课的路由上只需一行：`r.Use(RateLimitMiddleware(rdb, 10, 60))`。

> **使用红线（呼应第二部分单线程原理）**：Lua 脚本运行期间会独占主线程，脚本里只放几行轻量原子逻辑，严禁写死循环或大范围扫描。

### 2. 跨机器分布式锁的竞态原理

第四课里，同一 Go 进程内的协程抢资源用 `sync.Mutex`。但部署 3 台 Go 实例后，每台机器内存里的 `sync.Mutex` 互不相通。借助 Redis 的 **`SetNX`（Key 不存在时才写入成功）**，就能做出跨机器共享的锁，必须守住三个由竞态推演出来的底线：

1. **原子加锁 + 必设过期时间（防死锁）**：用 `rdb.SetNX(ctx, lockKey, token, 5*time.Second)` 一步完成“抢坑位”和“设超时”。如果先抢锁再单独设超时，进程断电就会留下永不释放的死锁。
2. **写入唯一 `token`（防误删他人锁）**：假如实例 A 拿了 5 秒的锁，但 A 业务卡了 8 秒；第 5 秒锁自动过期后，实例 B 抢到了新锁；第 8 秒 A 醒来如果直接 `DEL lockKey`，就会把 B 正在用的锁删掉！所以每次加锁必须生成唯一的 UUID 作为 Value 存入。
3. **Lua 原子解锁（防校验与删除之间被插队）**：释放锁时不能在 Go 里先 `Get` 比对再 `Del`（两步之间锁可能正好过期被别人抢走），必须用 5 行 Lua 在 Redis 内部把“比对 `token` + 删除 Key”焊成原子一步：

```go
var unlockScript = redis.NewScript(`
if redis.call("GET", KEYS[1]) == ARGV[1] then
	return redis.call("DEL", KEYS[1])
else
	return 0
end
`)

func TryWithLock(ctx context.Context, rdb *redis.Client, lockKey string, ttl time.Duration, fn func() error) error {
	token := uuid.NewString() // 需 go get github.com/google/uuid

	// 1. 原子加锁（抢占坑位 + 超时防死锁）
	ok, err := rdb.SetNX(ctx, lockKey, token, ttl).Result()
	if err != nil {
		return err
	}
	if !ok {
		return errors.New("当前操作人数过多，请稍后重试")
	}

	// 2. 原子解锁（核对 token 一致再删除）
	defer func() {
		unlockCtx, cancel := context.WithTimeout(context.Background(), time.Second)
		defer cancel()
		_ = unlockScript.Run(unlockCtx, rdb, []string{lockKey}, token).Err()
	}()

	return fn()
}
```

> **清醒认识边界**：这套锁足以胜任“防重复提交、选课防并发超卖”等绝大多数场景；如果业务耗时可能超过锁超时，工业界会加后台定时续期（看门狗）；在金融强一致场景下则常配合数据库事务或基于共识算法的 Etcd。

把第四课、第七课和今天的并发工具连成一条线，整个后端的并发世界观就彻底贯通了：

| 课程 | 并发控制工具 | 保护的并发边界 |
| --- | --- | --- |
| **第四课** | `sync.Mutex` / `channel` | 同一 Go 进程内的多个 goroutine |
| **第七、八课** | 数据库事务 + InnoDB 行锁 | 同一 MySQL 实例里的多个并发连接 |
| **第十课** | Redis `SetNX` + Lua | 跨多台机器、多服务实例的分布式集群 |

---

## 第六部分：课后实操案例集（先下去动手做）

课堂把核心原理、避坑点和架构思路都讲清楚了，下面 3 个案例按难度递增，建议课后按顺序在本地亲手敲完并逐项验收。

### 案例一（入门必做）：课程成绩排行榜服务

- **目标**：熟悉 `go-redis/v9` 连接池初始化与 ZSet（跳表）核心 API，不依赖 MySQL 即可独立跑通。
- **需要实现的接口**：
  ```go
  type RankService struct {
      rdb *redis.Client
  }
  // 1. 提交或更新某位学生的课程分数（提示：ZAdd）
  func (s *RankService) SetScore(ctx context.Context, courseID int64, studentName string, score float64) error
  // 2. 查询课程前 N 名，高分在前（提示：ZRevRangeWithScores）
  func (s *RankService) TopN(ctx context.Context, courseID int64, n int64) ([]redis.Z, error)
  // 3. 查询某位学生的实时名次，返回从 1 开始的名次（提示：ZRevRank，注意处理 redis.Nil）
  func (s *RankService) GetRank(ctx context.Context, courseID int64, studentName string) (int64, error)
  ```
- **验收标准**：
  1. Key 遵循 `rank:course:<courseID>` 分层规范；
  2. 写入 5 名同学成绩并修改其中 1 名同学的分数使其反超，打印 Top 3 与指定同学的最新名次，同时验证查询未上榜同学时能正确识别 `redis.Nil`；
  3. **原理小验证**：在 `redis-cli` 中用 `OBJECT ENCODING rank:course:10` 观察只有 5 个人时 ZSet 的底层编码（是否是紧凑编码 `listpack`？）。

### 案例二（核心必做）：为第八课 `StudentRepository` 无侵入接入缓存

- **目标**：用装饰器模式包装第八课的 `GORMStudentRepo`，完整落地 **Cache-Aside + 写删一致 + 三类故障防护**。
- **分两阶段推进**：
  - **阶段 1（跑通基础版）**：新建 `CachedStudentRepo`，实现 `GetByID`（先查 Redis → 未命中查 MySQL → 回填 Redis 并设 5 分钟 TTL，Redis 报错时打日志并降级查库）和 `UpdateAge`（先更 MySQL，再删 Redis Key）。
  - **阶段 2（补齐生产三防）**：
    1. **防穿透**：MySQL 返回 `gorm.ErrRecordNotFound` 时，向 Redis 写入空标记 `"__EMPTY__"`（TTL 30 秒），读到该标记直接返回未找到；
    2. **防雪崩**：将固定 TTL 改为 `基础 TTL + rand.IntN(60) 秒` 的随机抖动；
    3. **防击穿**：引入 `golang.org/x/sync/singleflight`，用 `sf.Do(key, ...)` 合并同 Key 并发回源。
- **验收标准**：
  1. 在 `GORMStudentRepo.GetByID` 里加一行日志（如 `log.Println("hit mysql")`）：连续查两次同一学生，只有第 1 次打印 MySQL 日志；调用 `UpdateAge` 后再查，拿到更新后的年龄；
  2. 编写并发单元测试：起 50 个 goroutine 同时查询同一个未缓存的学生 ID，断言底层 `GetByID` 只被调用了 **1 次**。

### 案例三（进阶选做）：Gin IP 限流中间件与分布式锁

- **目标**：掌握 `redis.NewScript` 执行轻量 Lua 脚本，打通第六课 Gin 中间件与第四课锁概念的分布式升级。
- **任务 A（限流中间件）**：
  - 使用第五部分的 5 行限流 Lua 脚本，实现 `RateLimitMiddleware(rdb *redis.Client, limit int64, windowSec int) gin.HandlerFunc`；
  - 按 `ratelimit:<ClientIP>` 计数，超限返回 HTTP `429 Too Many Requests`；Redis 异常时放行（fail-open）并记录日志。
  - **验收**：挂载到任意 Gin 路由（设 60 秒限 5 次），连续发 7 次请求，验证前 5 次 `200`、后 2 次 `429`。
- **任务 B（分布式锁）**：
  - 实现 `TryWithLock(ctx context.Context, rdb *redis.Client, lockKey string, ttl time.Duration, fn func() error) error`；
  - 加锁用 `SetNX` 配合唯一 `uuid.NewString()`，解锁在 `defer` 中使用第五部分的 Lua 脚本校验 `token` 一致后再删除。
  - **验收**：开 10 个 goroutine 同时抢同一把锁（在 `fn` 内 `time.Sleep(100 * time.Millisecond)`），验证同一时刻最多只有 1 个协程抢锁成功。

---

走到这里，整套十节 Go 后端课程的主干知识已经完全闭环：从语言与并发底座（第 1–4 课）、网络协议与 Web 框架（第 5–6 课）、MySQL 存储原理与分层抽象（第 7–8 课），一直到全栈存储体系与 Redis 原理及工程实战（第 9–10 课）。把文末这三个案例亲手敲通并跑过验收测试，你就真正具备了独立搭建现代 Go 后端服务的能力。
