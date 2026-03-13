# kiro.rs 多账号高并发风险控制改造方案

> 基于当前仓库真实实现撰写：`/root/.openclaw/workspace/repos/kiro.rs`  
> 目标：在**不推翻现有 Anthropic 兼容层 / Kiro Provider / Token 刷新机制**的前提下，把当前的“多凭据切换器”升级为“多账号高并发风险感知调度器”，降低异常率、限流放大和账号失效风险。

---

## 1. 背景与目标

### 1.1 当前项目定位

`kiro.rs` 当前已经具备：

- Anthropic Claude API 兼容层
- Kiro/AWS 上游协议转换
- Social / IdC Token 自动刷新
- 多凭据支持
- `priority` / `balanced` 两种负载模式
- 401/403 失败计数与禁用
- 402 `MONTHLY_REQUEST_COUNT` 额度耗尽禁用
- 凭据级代理配置
- Admin API / Admin UI

这些能力说明：

> 当前项目已经是一个**能跑的多凭据代理**，但还不是一个**高并发、风险感知、账号保护优先**的调度系统。

### 1.2 当前真实短板

基于源码分析，当前与“多账号 + 高并发 + 降风险”直接相关的主要短板是：

1. **调度维度过少**：当前只看 `priority`、`success_count`、`disabled`
2. **没有账号级最大并发控制**
3. **没有账号级请求速率控制**
4. **429 只重试，不降权、不冷却**
5. **错误状态过粗**：基本只有可用 / disabled
6. **存在“所有自动禁用凭据全部复活”的自愈逻辑**，对连续异常场景有放大风险
7. **没有 session stickiness（会话粘性）**
8. **refresh 节流是全局锁，不是账号级保护**
9. **Admin 缺乏风险控制所需的实时观测字段**

### 1.3 本方案目标

本方案目标不是“彻底反风控”或“保证不出问题”，而是：

- 降低单账号被瞬时打爆的概率
- 降低 429/403/refresh 异常被放大的概率
- 降低多账号被同步拖死的概率
- 提高异常情况下的可恢复性与可观测性
- 保持当前项目的轻量部署特性与现有 API 兼容性

---

## 2. 基于当前源码的现状评估

### 2.1 凭据模型现状

文件：`src/kiro/model/credentials.rs`

当前 `KiroCredentials` 已包含：

- `id`
- `access_token`
- `refresh_token`
- `expires_at`
- `auth_method`
- `priority`
- `region` / `auth_region` / `api_region`
- `machine_id`
- `email`
- `subscription_title`
- `proxy_url` / `proxy_username` / `proxy_password`
- `disabled`

**评价**：
- 已经具备“多账号调度”的基础静态配置结构
- 但缺少“风险控制”相关静态参数，比如：
  - 最大并发
  - 最大 RPM
  - 冷却参数
  - 风险标签 / 分组

### 2.2 调度逻辑现状

文件：`src/kiro/token_manager.rs`

当前调度入口：
- `select_next_credential(model)`
- `acquire_context(model)`

当前行为：

#### `priority` 模式
- 选择 `priority` 最小的可用凭据

#### `balanced` 模式
- 选择 `success_count` 最少的凭据
- 平局按 `priority`

**评价**：
- `priority` 适合作为主备模式
- `balanced` 目前并不是真正的“高并发均衡”
- `success_count` 是历史累计指标，不是实时负载指标
- 不能反映：
  - 当前 inflight 请求数
  - 最近 429 压力
  - 最近失败率
  - 是否正在冷却

### 2.3 错误分类现状

文件：`src/kiro/provider.rs`

当前 `call_api_with_retry()` / `call_mcp_with_retry()` 的核心行为：

- `400`：直接返回，不重试
- `401/403`：`report_failure()`，计失败、可能禁用并切换凭据
- `402 MONTHLY_REQUEST_COUNT`：`report_quota_exhausted()`，直接禁用
- `408/429/5xx`：指数退避重试，但**不禁用、不降权、不切换**
- 网络错误：重试，不禁用

**评价**：
- 该分类比很多同类项目已经成熟
- 但对“高并发下保护账号”还不够
- 429 被视为“瞬态错误”是合理的，但缺少“降温”机制

### 2.4 状态机现状

当前运行时状态大致包含：

- `failure_count`
- `disabled`
- `disabled_reason`
- `success_count`
- `last_used_at`

**评价**：
- 适合做基本容灾
- 不足以做风险感知调度

### 2.5 当前最危险的一段逻辑

文件：`src/kiro/token_manager.rs`，`acquire_context()`

当所有凭据都因 `TooManyFailures` 自动禁用时，当前逻辑会：

- 自动重置失败计数
- 自动重新启用这些账号
- 再次参与选择

**评价**：
- 对“服务连续性”有帮助
- 对“风险收敛”不利
- 在高并发异常场景中，可能把短时异常放大成持续打压

---

## 3. 设计原则

本方案遵循以下原则：

### 3.1 不改外部 API 兼容层语义
保持以下能力不受影响：

- `/v1/messages`
- `/v1/models`
- `/cc/v1/*`
- tool / stream / count tokens 兼容层

### 3.2 不推翻现有 Provider / TokenManager 主体结构
重点是在现有结构上增强，而不是重写。

### 3.3 从“可用性优先”转向“可用性 + 风险控制并重”
不再只关注“有没有下一个账号能顶上”，而是关注：

- 这个账号现在该不该继续承压
- 是否需要降温
- 是否应该暂时不再参与调度

### 3.4 先做轻量级状态机，不一步到位过度平台化
避免一上来引入数据库、分布式调度、复杂队列。
第一阶段仍然保持：

- 单进程
- 单节点
- 本地文件持久化

---

## 4. 目标架构

将当前架构升级为：

### 当前
`Anthropic API -> KiroProvider -> MultiTokenManager -> Credentials`

### 目标
`Anthropic API -> KiroProvider -> Risk-Aware Scheduler(TokenManager增强) -> Credential Runtime State -> Credentials`

其中新增的核心能力是：

1. **账号实时状态**
2. **账号级并发控制**
3. **账号级速率控制**
4. **429 冷却机制**
5. **会话粘性**
6. **细粒度状态机**
7. **更好的 Admin 可观测性**

---

## 5. 改造方案总览

建议分 3 个阶段实施。

---

# Phase 1：最低成本、最高收益的风险控制增强

## 5.1 新增运行时状态字段

文件：`src/kiro/token_manager.rs`

在当前 `CredentialEntry`（或等价运行时结构）中新增：

```rust
pub struct CredentialRuntimeState {
    pub inflight_requests: u32,
    pub cooldown_until: Option<String>,
    pub last_error_at: Option<String>,
    pub last_429_at: Option<String>,
    pub consecutive_429: u32,
    pub consecutive_auth_failures: u32,
    pub refresh_failure_count: u32,
    pub last_refresh_at: Option<String>,
}
```

也可以直接合并进当前 entry 结构，先不单独拆类型。

### 目的
用于支持：
- 实时负载判断
- 冷却判断
- 429 风险累计
- 鉴权失败隔离
- refresh 异常保护

---

## 5.2 给每个凭据增加最大并发限制

文件：`src/kiro/model/credentials.rs`

新增字段：

```rust
#[serde(default)]
pub max_concurrency: Option<u32>,
```

并提供默认值回退（来自全局配置或常量）。

文件：`src/model/config.rs`

新增全局默认配置：

```rust
#[serde(default)]
pub default_max_concurrency_per_credential: Option<u32>,
```

建议默认值：
- `1` 或 `2`

### 调度行为
在 `select_next_credential()` 中过滤：

- 若 `inflight_requests >= max_concurrency`，则该账号暂不参与选择

### 生命周期
- `acquire_context()` 成功拿到账号时：`inflight_requests += 1`
- 请求结束（成功/失败/额度耗尽/429 等）统一 `inflight_requests -= 1`

### 预期收益
- 避免单账号被瞬时打爆
- 使 `balanced` 真正具备实时约束基础

---

## 5.3 引入 429 冷却机制

文件：`src/kiro/token_manager.rs`

新增方法：

```rust
pub fn report_rate_limited(&self, id: u64)
```

行为建议：
- `last_429_at = now`
- `consecutive_429 += 1`
- 设置 `cooldown_until`

建议冷却时间：
- 第 1 次 429：30 秒
- 连续第 2 次：120 秒
- 连续第 3 次及以上：300 秒

指数退避即可。

### 调度过滤
在 `select_next_credential()` 中，若：
- `cooldown_until > now`
则该账号暂不参与调度

### 注意
429 不应直接禁用账号。
它代表“当前不适合继续压这个账号”，不是“账号必坏”。

---

## 5.4 修改 `balanced` 模式为“风险感知最小负载”

当前：

```rust
.min_by_key(|e| (e.success_count, e.credentials.priority))
```

建议改为基于实时评分：

### 候选过滤
先过滤掉：
- `disabled == true`
- `cooldown_until` 未过
- `inflight_requests >= max_concurrency`
- 不支持目标模型（如当前 opus 逻辑）

### 候选评分
建议第一版使用简单分数：

```text
score =
  inflight_requests * 100
+ consecutive_429 * 50
+ consecutive_auth_failures * 80
+ priority * 10
```

分数最低者优先。

### 说明
- `inflight_requests` 权重最大，优先防止过载
- `consecutive_429` 次之，反映节流压力
- `priority` 仅作为偏好，不再压过实时状态

### 预期收益
让 `balanced` 从“历史成功数均衡”升级为“实时风险感知均衡”。

---

## 5.5 取消“所有自动失败账号自动复活”

当前逻辑（`acquire_context()` 中）应修改：

### 当前行为
- 所有 `TooManyFailures` 自动清零复活

### 建议改为
- **不要自动恢复 `TooManyFailures`**
- 只允许：
  - Admin 手动 reset
  - 或引入单独的低频恢复策略（见 Phase 2）

### 原因
在高并发异常时，自动复活会把问题放大。

---

# Phase 2：补足会话粘性与账号节流

## 5.6 增加 Session Stickiness（会话粘性）

### 背景
当前每次请求取账号，主要取决于池状态。没有显式“同一会话尽量使用同一账号”。

### 设计
新增运行时缓存：

```rust
HashMap<String, StickyBinding>
```

其中：

```rust
pub struct StickyBinding {
    pub credential_id: u64,
    pub expires_at: String,
}
```

### session key 来源
优先级建议：
1. `metadata.user_id`
2. conversation/session id
3. 请求头显式 sticky key（可后续扩展）

### 行为
- 若 session key 命中且账号仍可用：优先使用该账号
- 若该账号冷却/禁用/额度耗尽：重新选择，并更新绑定
- 绑定 TTL：建议 10~30 分钟

### 收益
- 降低单会话跨账号漂移
- 使行为更加稳定
- 减少系统“频繁切号”的异常感

---

## 5.7 增加账号级 RPM 窗口

### 背景
单靠 inflight 不够，账号可能短时间内快速接到大量短请求。

### 设计
每个账号维护最近 60 秒请求时间戳队列，或者轻量级时间桶：

```rust
VecDeque<Instant>
```

新增配置：

在 `KiroCredentials`：
```rust
pub max_requests_per_minute: Option<u32>
```

在 `Config`：
```rust
pub default_max_requests_per_minute: Option<u32>
```

### 调度规则
若账号近 60 秒请求数已达上限，则跳过。

### 收益
- 防止账号短时突刺
- 降低 429 爆发概率

---

## 5.8 刷新失败的账号级冷却

### 当前问题
`refresh_lock` 是全局锁；虽然避免了并发刷新，但没有“账号级失败后冷却”。

### 设计
新增：
- `refresh_failure_count`
- `next_refresh_allowed_at`

### 行为
若某账号 refresh 连续失败：
- 第 1 次失败：1 分钟后再试
- 第 2 次失败：5 分钟后再试
- 第 3 次失败：30 分钟后再试

### 注意
refresh 失败不等同于普通 API 失败，应单独状态管理。

---

# Phase 3：补观测与管理面

## 5.9 扩展 Admin 状态展示

文件：
- `src/admin/types.rs`
- `src/admin/service.rs`
- `src/admin/handlers.rs`

当前可见字段主要有：
- `priority`
- `disabled`
- `failure_count`
- `success_count`
- `last_used_at`
- `proxy_url`

### 建议新增字段

```rust
pub inflight_requests: u32,
pub cooldown_until: Option<String>,
pub consecutive_429: u32,
pub consecutive_auth_failures: u32,
pub refresh_failure_count: u32,
pub health_state: String,
pub recent_requests_per_minute: u32,
```

### `health_state` 建议值
- `healthy`
- `busy`
- `cooling`
- `throttled`
- `auth-failed`
- `quota-exhausted`
- `disabled-manual`

### 收益
- 让运维能看清“为什么某账号没被调度”
- 不再只是“这个号 disabled 了没”这种粗粒度判断

---

## 5.10 持久化轻量统计与冷却状态

当前项目已持久化：
- `success_count`
- `last_used_at`

建议扩展：
- 可选持久化 `cooldown_until`
- 可选持久化 `disabled_reason`
- 不强求持久化 inflight（重启归零可接受）

### 说明
第一阶段可先不落盘所有运行态，只落关键冷却信息即可。

---

## 5.11 增加管理操作接口

建议新增 Admin API：

- `POST /credentials/:id/cooldown/reset`
- `POST /credentials/:id/throttle`
- `POST /credentials/:id/health/reset`

方便人工干预，不必只能 disable/reset。

---

## 6. 状态机设计

建议将当前粗状态细化为：

### 6.1 状态定义

#### `Healthy`
- 正常可调度

#### `Busy`
- 可调度但 inflight 较高
- 若到达上限则不再分配

#### `Cooling`
- 因 429/refresh 异常进入短期冷却
- 冷却到期可自动恢复

#### `AuthFailed`
- 401/403 连续达到阈值
- 不自动恢复，需人工 reset 或专门恢复策略

#### `QuotaExceeded`
- 402 + `MONTHLY_REQUEST_COUNT`
- 不自动恢复

#### `DisabledManual`
- 人工禁用
- 仅人工恢复

### 6.2 状态转换规则

- `Healthy -> Cooling`：连续 429 或 refresh 失败
- `Healthy -> AuthFailed`：连续 401/403 超阈值
- `Healthy -> QuotaExceeded`：命中月额度耗尽
- `Healthy -> DisabledManual`：人工禁用
- `Cooling -> Healthy`：冷却到期
- `AuthFailed -> Healthy`：人工 reset
- `DisabledManual -> Healthy`：人工启用

---

## 7. 关键代码改动建议

## 7.1 `src/kiro/model/credentials.rs`

### 新增字段

```rust
pub max_concurrency: Option<u32>,
pub max_requests_per_minute: Option<u32>,
pub cooldown_base_seconds: Option<u32>,
pub auth_failure_disable_threshold: Option<u32>,
pub tags: Option<Vec<String>>,
```

### 说明
- 全部可选，便于兼容旧配置
- 不配置则走全局默认值

---

## 7.2 `src/model/config.rs`

### 新增字段

```rust
pub default_max_concurrency_per_credential: Option<u32>,
pub default_max_requests_per_minute: Option<u32>,
pub cooldown_on_429_seconds: Option<u32>,
pub cooldown_on_refresh_failure_seconds: Option<u32>,
pub enable_session_stickiness: Option<bool>,
pub sticky_session_ttl_seconds: Option<u32>,
pub enable_auto_recovery_for_too_many_failures: Option<bool>,
```

### 默认建议
- `default_max_concurrency_per_credential = 1`
- `default_max_requests_per_minute = 10`（起步保守）
- `cooldown_on_429_seconds = 30`
- `cooldown_on_refresh_failure_seconds = 60`
- `enable_session_stickiness = true`
- `sticky_session_ttl_seconds = 1800`
- `enable_auto_recovery_for_too_many_failures = false`

---

## 7.3 `src/kiro/token_manager.rs`

### 核心改造点

#### A. 扩展运行时 entry
增加：
- inflight
- cooldown
- 429 计数
- auth failure 计数
- refresh failure 计数
- 可选 rpm 窗口

#### B. 重写 `select_next_credential()`
改为：
1. 过滤 disabled / cooldown / 并发已满 / RPM 超限 / 不支持模型
2. 若命中 sticky binding，优先返回
3. 否则按评分选择

#### C. 调整 `acquire_context()`
- 获取账号成功后增加 inflight
- 不再自动复活 `TooManyFailures`

#### D. 增加释放逻辑
建议新增一个统一收尾方法：

```rust
pub fn finish_request(&self, id: u64, outcome: RequestOutcome)
```

其中：

```rust
pub enum RequestOutcome {
    Success,
    AuthFailure,
    RateLimited,
    QuotaExceeded,
    RefreshFailure,
    TransientFailure,
    ClientError,
}
```

由 `finish_request()` 统一：
- `inflight -= 1`
- 更新各类计数和状态

避免在多处分散维护 inflight / cooldown / failure_count。

---

## 7.4 `src/kiro/provider.rs`

### 当前问题
错误分类已经做了一部分，但状态更新散在：
- `report_success`
- `report_failure`
- `report_quota_exhausted`

### 建议改法
统一改为调用：

```rust
finish_request(ctx.id, RequestOutcome::Xxx)
```

对应映射：

- `2xx` -> `Success`
- `401/403` -> `AuthFailure`
- `402 MONTHLY_REQUEST_COUNT` -> `QuotaExceeded`
- `429` -> `RateLimited`
- `408/5xx/网络错误` -> `TransientFailure`
- `400/其他4xx` -> `ClientError`

### 收益
- 所有请求收尾逻辑统一
- 减少漏 decrement inflight 的风险
- 状态管理集中，后续好维护

---

## 7.5 `src/admin/types.rs` / `src/admin/service.rs`

新增 runtime 观测字段，并扩展 Admin API 输出，便于运营与排障。

---

## 8. 推荐调度算法（第一版）

建议第一版不要过度复杂，使用可解释的规则优先。

### 8.1 选择流程

#### Step 1：过滤不可选账号
- `disabled == true`
- `cooldown_until > now`
- `inflight_requests >= max_concurrency`
- `rpm >= max_requests_per_minute`
- 不支持目标模型

#### Step 2：sticky session 优先
- 若 session 已绑定可用账号，直接命中

#### Step 3：评分选择

```text
score =
  inflight_requests * 100
+ consecutive_429 * 50
+ consecutive_auth_failures * 80
+ priority * 10
```

取最小值。

### 8.2 原则
- 先保证不过载
- 再尽量避开高风险账号
- 最后才考虑 priority 偏好

---

## 9. 测试方案

该改造必须补测试，否则风险会很高。

## 9.1 TokenManager 单元测试

新增测试场景：

1. **inflight 达上限不再分配**
2. **429 后进入 cooldown，不再被选中**
3. **cooldown 到期后恢复**
4. **401/403 达阈值后进入 AuthFailed**
5. **QuotaExceeded 不自动恢复**
6. **sticky session 命中同一账号**
7. **sticky session 账号失效后迁移**
8. **balanced 选择低风险账号而不是低 success_count 账号**

## 9.2 Provider 集成测试

新增模拟：

- 2xx
- 401
- 403
- 402 MONTHLY_REQUEST_COUNT
- 429
- 5xx
- network error

验证：
- inflight 是否正确释放
- cooldown 是否正确生效
- quota 是否正确禁用
- auth failure 是否正确隔离

## 9.3 回归要求

原有能力不能退化：
- 单账号模式仍应正常
- 旧配置文件不报错
- Admin 旧接口兼容
- priority 模式仍可当主备模式使用

---

## 10. 实施顺序建议

## 第一批（必须先做）
1. 新增 inflight 状态
2. 新增 max_concurrency
3. 新增 429 cooldown
4. 改造 balanced 选择逻辑
5. 去掉所有自动失败账号自动复活

## 第二批（强烈建议）
6. 加 session stickiness
7. 加账号级 RPM 限制
8. 增加 refresh 失败冷却
9. 扩展 Admin 观测字段

## 第三批（后续增强）
10. 更细粒度的标签路由（按任务类型/模型类型分组账号）
11. 更完整的状态持久化
12. 后台恢复探测机制

---

## 11. 风险与取舍

### 11.1 为什么不建议一步到位做分布式调度
因为当前项目是：
- 单进程 Rust 服务
- 文件配置驱动
- 本地持久化

直接引入：
- DB
- Redis
- 跨实例调度
- 分布式锁

会明显抬高复杂度，且偏离当前项目定位。

### 11.2 为什么先做 runtime state 而不是先重构 provider
因为最大问题不在协议兼容，而在：
- 账号被如何分配
- 异常后如何降温
- 高并发下如何不把某个号打爆

这些都在调度层。

### 11.3 为什么不建议 429 直接禁号
429 往往代表节流，不代表账号坏掉。
直接禁用会让可用账号池缩得过快，反而更不稳。
正确做法是：
- 临时冷却
- 降权
- 过期自动恢复

---

## 12. 最终结论

基于当前 `kiro.rs` 的真实实现，项目已经具备：

- 多账号基础能力
- Token 生命周期管理
- 凭据切换能力
- 基础 Admin 管理能力

但它当前仍然更接近：

> **多凭据容灾代理**

而不是：

> **高并发风险感知调度系统**

如果目标是“多账号、高并发情况下尽量降低异常与账号失效风险”，最值得做的不是重写，而是：

### 把它升级成“轻量级账号调度器”
重点补齐：
- 账号级并发
- 账号级速率
- 429 冷却
- 会话粘性
- 更细状态机
- 可观测性

这是与当前代码结构最兼容、ROI 最高、最容易逐步落地的路线。

---

## 13. 附：建议新文件/模块拆分（可选）

如果第二轮要做代码整理，建议新增：

- `src/kiro/scheduler.rs`  
  负责凭据选择逻辑

- `src/kiro/runtime_state.rs`  
  负责运行时状态结构与评分逻辑

- `src/kiro/sticky.rs`  
  负责 session stickiness

第一阶段如果想少改文件，也可以先全部放在 `token_manager.rs`，但建议在第二阶段拆出。

---

## 14. 推荐下一步

基于本方案，下一步最适合直接继续做的是：

1. 输出 **按文件拆分的开发任务清单**
2. 给出 **关键结构体与函数签名草案**
3. 再开始编码

不建议跳过设计直接改，因为当前状态管理逻辑已经足够复杂，直接下手容易把成功/失败/重试/refresh 流程改乱。
