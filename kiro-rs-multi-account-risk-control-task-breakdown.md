# kiro.rs 多账号高并发风险控制开发任务拆解

> 基于 `kiro-rs-multi-account-risk-control-plan.md` 拆解的可执行任务清单。

## Phase 1（本轮目标）

### 1. 配置模型扩展
- 文件：`src/kiro/model/credentials.rs`
- 新增字段：
  - `max_concurrency`
  - `max_requests_per_minute`
  - `cooldown_base_seconds`
  - `auth_failure_disable_threshold`
  - `tags`
- 要求：全部可选，兼容旧配置

- 文件：`src/model/config.rs`
- 新增字段：
  - `default_max_concurrency_per_credential`
  - `default_max_requests_per_minute`
  - `cooldown_on_429_seconds`
  - `cooldown_on_refresh_failure_seconds`
  - `enable_session_stickiness`
  - `sticky_session_ttl_seconds`
  - `enable_auto_recovery_for_too_many_failures`
- 要求：提供默认值，不破坏旧配置加载

### 2. 运行时状态增强
- 文件：`src/kiro/token_manager.rs`
- 扩展凭据运行时状态：
  - `inflight_requests`
  - `cooldown_until`
  - `last_error_at`
  - `last_429_at`
  - `consecutive_429`
  - `consecutive_auth_failures`
  - `refresh_failure_count`
  - `last_refresh_at`
- 要求：初始化完整，现有逻辑不崩

### 3. Phase 1 调度逻辑改造
- 文件：`src/kiro/token_manager.rs`
- 修改 `select_next_credential()`：
  - 过滤 cooldown 中账号
  - 过滤 inflight 超限账号
  - `balanced` 改为风险感知评分
- 要求：`priority` 模式语义保留

### 4. 请求生命周期管理
- 文件：`src/kiro/token_manager.rs`
- 新增：
  - `report_rate_limited(id)`
  - `begin_request(id)` / `end_request(id)` 或等价方法
- 文件：`src/kiro/provider.rs`
- 接入：
  - 成功/失败/429/额度耗尽路径都正确更新 inflight 与状态

### 5. 去掉危险自愈
- 文件：`src/kiro/token_manager.rs`
- 修改 `acquire_context()`：
  - 默认不再自动恢复 `TooManyFailures`
  - 仅受显式配置 `enable_auto_recovery_for_too_many_failures` 控制

### 6. 测试补齐
- 文件：`src/kiro/token_manager.rs`（现有 tests）
- 补测试：
  - inflight 上限
  - cooldown 过滤
  - balanced 风险选择
  - auto recovery 开关

## 验收标准（本轮）
- 旧配置文件可正常加载
- 单账号模式不退化
- 多账号模式新增 inflight/cooldown 风险控制
- 429 不再只是原地重试，而是进入账号级冷却
- `cargo test` 通过
