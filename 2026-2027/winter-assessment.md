# 2026-2027 后端寒假考核方案

后端考核方案，本次分为 abcd 四个方案，需要满足选择方案的要求并将项目托管到 github 上并设置成 public

---

## 一、定性赛道（A / B / C）

以下三个赛道的接口路径与字段均为**参考设计（Reference Only）**，允许根据自己的领域建模调整命名、补充字段或更换分页风格，只需保证整体 RESTful 语义自洽并在文档中写清楚即可。

### 选项 A：高并发校园活动预约与抢票系统（写竞争 & 状态机导向）

#### 最低必做功能（及格底线）

1. **用户与鉴权**：注册（密码加盐哈希）、登录（JWT / Session）、基础角色区分（普通用户 / 管理员）及防越权校验（禁止查询或操作他人订单）。
2. **活动管理**：管理员创建/查看活动，普通用户分页查看活动列表与活动详情。
3. **抢票与并发安全**：校验售票时间窗，高并发下**严禁超卖**，保证**同一用户同一活动仅限 1 张有效票**（且退票后允许重约）。
4. **Redis 接入**：至少落地一项实质性 Redis 场景（活动详情 Cache-Aside 缓存、抢票接口限流，或热门活动榜）。

#### 参考接口与字段

| 接口 | 方法与参考路径 | 参考请求字段 | 参考响应核心字段 |
| --- | --- | --- | --- |
| 注册 / 登录 | `POST /api/v1/auth/register`<br>`POST /api/v1/auth/login` | `username`, `password` | `user_id`, `role`, `access_token`, `expires_in` |
| 创建活动 | `POST /api/v1/admin/events` | `title`, `location`, `total_stock`, `sale_start_at`, `sale_end_at`, `event_at` | `event_id`, `remaining_stock`, `status` |
| 活动列表 / 详情 | `GET /api/v1/events`<br>`GET /api/v1/events/:id` | Query: `page`, `page_size`, `status` | `items[]`, `total` / 单条活动详情与实时余票 |
| 抢票预约 | `POST /api/v1/events/:id/reserve` | Header: `Authorization`（可选 `X-Idempotency-Key`） | `order_no`, `event_id`, `status`, `expires_at` |
| 订单确认 / 取消 | `POST /api/v1/orders/:order_no/confirm`<br>`POST /api/v1/orders/:order_no/cancel` | Path: `order_no` | `order_no`, `status`, `updated_at` |
| 我的订单 | `GET /api/v1/orders` | Query: `status`, `page`, `page_size` | `items[]`（含 `order_no`, `event_id`, `status`, `created_at`） |

#### 自由拓展空间

- 后台 Goroutine / Redis 延迟队列自动回收超时未确认订单；
- Redis Lua 原子预扣库存 + 异步落库，或压测对比「DB 行锁 vs 乐观条件更新 vs Redis 预扣」的吞吐差异；
- 写操作幂等性设计（`X-Idempotency-Key`）与 Redis 宕机降级。
- **订单状态流转**：支持 `PENDING` → `CONFIRMED`（确认）以及 `PENDING / CONFIRMED` → `CANCELLED`（取消/退票并释放库存，并发重复取消不得多加库存）。
- 其他功能扩展

---

### 选项 B：轻量技术社区 / 校园问答平台（读多写少 & 缓存架构导向）

#### 最低必做功能（及格底线）

1. **用户与鉴权**：注册、登录、个人资料查看；写操作严格校验资源归属权（仅作者可修改/删除自己的帖子与评论）。
2. **内容核心流**：发帖、改删帖、按分类/关键词分页查询帖子列表、查看帖子详情；支持基础评论（做到一级或二级回复即可，无需强求无限嵌套树）。
3. **互动与防重**：点赞/取消点赞（防重复计数、防并发点赞数错乱）。
4. **缓存架构**：帖子详情走 Cache-Aside 缓存，需考虑空值防穿透、热点 Key 防击穿（如 `singleflight`）以及更新帖子时的缓存失效策略。


#### 参考接口与字段

| 接口 | 方法与参考路径 | 参考请求字段 | 参考响应核心字段 |
| --- | --- | --- | --- |
| 用户鉴权 | `POST /api/v1/auth/register`<br>`POST /api/v1/auth/login` | `username`, `password` | `user_id`, `access_token` |
| 发布 / 编辑帖子 | `POST /api/v1/posts`<br>`PUT /api/v1/posts/:id` | `title`, `content`, `category`, `tags[]` | `post_id`, `author_id`, `created_at`, `updated_at` |
| 帖子列表 / 详情 | `GET /api/v1/posts`<br>`GET /api/v1/posts/:id` | Query: `page`, `page_size`, `category`, `keyword`, `sort` | `id`, `title`, `summary`, `author`, `view_count`, `like_count`, `comment_count` |
| 点赞 / 取消点赞 | `POST /api/v1/posts/:id/like`<br>`DELETE /api/v1/posts/:id/like` | Path: `id` | `liked` (bool), `like_count` |
| 评论发表与列表 | `POST /api/v1/posts/:id/comments`<br>`GET /api/v1/posts/:id/comments` | `content`, `parent_id`（可选） | `comment_id`, `user_id`, `content`, `parent_id`, `created_at` |
| 热门排行榜 | `GET /api/v1/posts/hot` | Query: `limit`（默认 10） | `items[]`（含 `post_id`, `title`, `hot_score`） |

#### 自由拓展空间

- 应用层 L1 本地内存缓存 + L2 Redis 多级缓存实现与失效协同；
- 浏览量/点赞数先写 Redis 缓冲，再通过后台协程定时批量刷回 MySQL；
- 对比 Offset 分页与游标分页（Cursor Pagination）的慢查询性能，并附 `EXPLAIN` 分析。
- **Redis 榜单**：基于 Redis ZSet 实现热门帖子排行榜（如按浏览量、点赞数加权计算）。
- 其他功能
---

### 选项 C：高吞吐短链服务与实时访问分析引擎（网络协议 & 性能调优导向）

#### 最低必做功能（及格底线）

1. **用户与短链管理**：注册登录；支持提交长链接生成短码（Base62 发号器或可控哈希，处理碰撞）、可选自定义别名与过期时间、停用/删除自己创建的短链。
2. **核心跳转链路**：访问短链执行 HTTP `302`（或可配置 `301`）重定向；不存在返回 `404`，已过期/禁用返回 `410` 或明确提示。
3. **热路径缓存与防穿透**：跳转优先命中缓存，能抵御大量随机不存在短码的缓存穿透攻击（空值缓存或布隆过滤器）。
4. **实时统计查询**：提供单条短链的 PV / UV 查询（可用 Redis HyperLogLog / Set 统计 UV）以及热门短链排行。

#### 参考接口与字段

| 接口 | 方法与参考路径 | 参考请求字段 | 参考响应核心字段 |
| --- | --- | --- | --- |
| 用户鉴权 | `POST /api/v1/auth/register`<br>`POST /api/v1/auth/login` | `username`, `password` | `user_id`, `access_token` |
| 创建短链 | `POST /api/v1/links` | `original_url`, `custom_code`（可选）, `expire_at`（可选） | `short_code`, `short_url`, `original_url`, `expire_at` |
| 短链跳转 | `GET /:code` | Path: `code` | HTTP `302 Found` + `Location: <original_url>` |
| 我的短链管理 | `GET /api/v1/links`<br>`DELETE /api/v1/links/:code` | Query: `page`, `page_size` | `items[]`（含 `short_code`, `original_url`, `status`, `created_at`） |
| 访问统计看板 | `GET /api/v1/links/:code/stats` | Query: `from`, `to` | `pv`, `uv`, `top_referers[]`, `daily_series[]` |
| 热门短链榜 | `GET /api/v1/links/hot` | Query: `limit` | `items[]`（含 `short_code`, `original_url`, `clicks`） |

#### 自由拓展空间

- 结合 Channel 攒批（定时或定量 Flush）+ Graceful Shutdown 保证服务重启时内存中的访问日志不丢失；
- 自研分片 LRU 内存缓存作为 L1 缓存；
- 使用 `wrk` / `hey` 压测 + `pprof` 火焰图定位跳转热路径瓶颈，输出单机 QPS 优化实录。
- . **异步访问采集**：短链跳转时**不得同步写数据库拖慢响应**，通过 Goroutine + Channel 异步采集访问日志（时间、IP、User-Agent、Referer）并落库/聚合。
- 其他功能

---

## 二、开放赛道

开放赛道与 A / B / C 享受完全同等的评优权重。

### D1：自拟业务系统

允许提交任意你真正想做、想长期维护的后端项目（例如校园二手交易、AI Agent 网关与会话记忆服务、个人订阅聚合器、**自建个人 Blog 后端**等），但必须满足以下准入门槛：

1. **技术栈硬要求**：必须包含 **Web 框架 + 关系型数据库（MySQL / PostgreSQL）+ Redis**，且各自承担不可替代的职责（不能为了凑数在代码里塞一个毫无意义的 `redis.Set("hello", "world")`）。
2. **复杂度对等原则**：工程与并发复杂度需与 A / B / C 处于同一水位，至少涵盖：完整的鉴权与权限隔离、合理的表结构与索引设计、至少一处明确的并发安全或缓存一致性问题处理。
3. **关于「搭建个人 Blog」的特别说明**：
   - **不达标形态**：直接套现成博客框架（如 Hexo / Halo）改配置，或仅实现「文章增删改查」的纯 CRUD 搬砖。
   - **达标与优秀形态**：从零设计后端，至少补齐真正有后端含金量的模块，例如：
     - 草稿/发布/定时发布状态机 + 管理员鉴权与文章版本历史；
     - 文章详情多级缓存（L1 内存 + L2 Redis）与改文时的缓存失效策略；
     - 基于 Redis 的阅读量/点赞防刷（同 IP / 用户去重）+ 定时异步批量回写数据库；
     - 热门文章 ZSet 榜单、评论频率限流中间件、全文搜索或标签索引优化，以及独立部署上线（Nginx 反向代理 + HTTPS + Docker）。

### D2：底层基础设施 / 造轮子赛道

如果你更想跳出常规业务 CRUD，直接展示对 Go 底层机制、反射、网络编程与系统设计的掌控力，可以选择手写一个高内聚、可测试的后端基础设施轮子。推荐方向（不限于此）：

#### 方向一：轻量级 ORM / 数据库抽象框架（类 GORM）

- **核心参考能力**：基于 `database/sql` 与反射解析 Struct Tag（表名、主键、列名）；链式 Query Builder（`Select` / `Where` / `Order` / `Limit` / `Insert` / `Update` / `Delete`）且严格生成参数化预编译 SQL 防注入；查询结果自动扫描映射回 Struct / Slice；原生支持 `context.Context` 与事务（`Begin` / `Commit` / `Rollback`）；支持 Hook 或拦截器机制（如慢 SQL 日志打印）。
- **验收方式**：对接真实 MySQL / SQLite 跑通完备的单元与集成测试，并附带一个基于自研 ORM 编写的迷你 Demo 服务。

#### 方向二：轻量级 Web 框架（类 Gin / Chi）

- **核心参考能力**：基于标准库 `net/http`（或更底层 `net`）；手写前缀树 / Radix Tree 路由（支持静态路径、参数路由 `:id`、通配符 `*filepath`）；路由分组（Group）与洋葱模型中间件（`Next` / `Abort`）；`Context` 封装与 `sync.Pool` 复用以降低 GC 压力；参数绑定与 JSON 渲染、Panic Recovery 中间件、服务优雅退出（Graceful Shutdown）。
- **验收方式**：完善的路由与中间件测试、Benchmark 基准测试（对比内存分配次数），并用该框架搭起一个可演示的迷你后端服务。

#### 方向三：其他硬核组件

- 例如：兼容 RESP 协议子集的 **迷你 Redis / 并发安全 KV 引擎**（支持 `redis-cli` 直连、TTL 过期策略、LRU 淘汰、AOF 持久化）；或 **轻量级异步任务队列 / 延迟调度器**（Worker Pool、失败指数退避重试、持久化与 HTTP 管理 API）。

---
### D3 其他方向

- 其他能证明你个人工程能力和后端水平的项目

## 三、统一交付物

- **源码仓库**：保留完整的 Git 开发提交记录（严禁最后一天单次打包提交!）。
- **一键运行环境**：`docker-compose.yml`（含 MySQL / Redis 等依赖与初始化 SQL）及清晰的 `README.md`（启动步骤、环境变量、账号说明）。
- **接口或使用文档**：业务赛道提供 Markdown / OpenAPI (Swagger) 接口文档；造轮子赛道提供 API 使用手册与可运行的 Example Demo。（可选，或只进行功能展示也可）
