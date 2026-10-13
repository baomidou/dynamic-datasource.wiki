# @DSTransactional 语义边界 | @DSTransactional Semantics

> 从 4.6 起，本文描述的语义由三线共享的契约测试锁定：
> `dynamic-datasource-test-common` 的 `AbstractPropagationContractTest`（12 个场景，Boot2/3/4 跑同一套断言）。

---

## 中文

### 七种传播行为

| 传播 | 无外层事务 | 有外层事务 |
| --- | --- | --- |
| `REQUIRED`（默认） | 新建事务 | 加入当前事务（同一 xid） |
| `REQUIRES_NEW` | 新建事务 | **挂起外层**，独立开新事务；内层提交/回滚不影响外层 |
| `NESTED` | 等同于 REQUIRED | 在当前事务内创建 **savepoint**；内层回滚只回到 savepoint，外层回滚连带内层 |
| `NOT_SUPPORTED` | 以非事务方式执行 | **挂起外层**，以非事务方式执行（连接自动提交，立即持久） |
| `SUPPORTS` | 以非事务方式执行 | 加入当前事务 |
| `MANDATORY` | **抛 `TransactionException`** | 加入当前事务 |
| `NEVER` | 以非事务方式执行 | **抛 `TransactionException`** |

### 回滚规则

- `rollbackFor` 默认 `{Exception.class}`：业务方法抛出 `Exception` 及其子类即回滚。
- **`Error` 一律回滚**（不会被当作"非回滚异常"放行提交）。
- `noRollbackFor` 优先级高于 `rollbackFor`。
- 业务体成功但提交阶段失败时，对外抛出 `TransactionSystemException`——"提交没成功"不会被伪装成成功。

### 语义边界（这些场景明确不受支持）

1. **跨线程不传播**：事务上下文（xid）是 ThreadLocal。在事务内提交线程池任务，新线程不在事务中（`@DS` 也会回落主库）。
2. **同类自调用不走切面**：与 Spring AOP 一致，`this.method()` 调用不会触发 `@DSTransactional` / `@DS`。请跨 bean 调用或自注入代理。
3. **非 public 方法默认不生效**：`aop.allowed-public-only=true`（默认）时仅 public 方法被拦截。
4. **与 Spring `@Transactional` 无关**：`@DSTransactional` 是自研的本地多库事务，不经过 `PlatformTransactionManager`，二者互不感知——外层是 Spring 事务时 `@DS` 不会切换（见 [@DS 在事务内不切换数据源](DS-Switching-Inside-Transactions)）；混用请显式规划边界。
5. **NESTED 需要数据库支持 savepoint**：创建 savepoint 失败（驱动/数据库不支持）会抛 `CannotCreateTransactionException`。外层尚未触碰任何连接时进入 NESTED 是安全的（无可挂 savepoint 的连接）。
6. **挂起 = 连接隔离**：`REQUIRES_NEW` / `NOT_SUPPORTED` 的"挂起"只解绑当前线程的 xid；外层事务的物理连接保持打开，内层在其独立连接上运行。
7. **一个事务内同一数据源复用同一物理连接**：`@DS` 切换到的新数据源会在同一 xid 下登记一条新连接，最终一起提交/回滚（这正是"本地多库事务"的实现方式，不是分布式事务）。

---

## English

### Propagation matrix

| Propagation | No outer transaction | Outer transaction present |
| --- | --- | --- |
| `REQUIRED` (default) | Start a new one | Join it (same xid) |
| `REQUIRES_NEW` | Start a new one | **Suspend** the outer one, run a fully independent transaction |
| `NESTED` | Same as REQUIRED | Create a **savepoint**; inner rollback rewinds to it, outer rollback also discards it |
| `NOT_SUPPORTED` | Run without a transaction | **Suspend** the outer one and run non-transactionally (auto-commit) |
| `SUPPORTS` | Run without a transaction | Join it |
| `MANDATORY` | **Throw `TransactionException`** | Join it |
| `NEVER` | Run without a transaction | **Throw `TransactionException`** |

### Rollback rules

- `rollbackFor` defaults to `{Exception.class}`; `Error` always rolls back.
- `noRollbackFor` takes precedence over `rollbackFor`.
- A commit-phase failure surfaces as `TransactionSystemException` — success is never faked.

### Explicit non-goals

1. **No cross-thread propagation** — the xid lives in a ThreadLocal; tasks submitted to pools run outside the transaction.
2. **No self-invocation interception** — `this.method()` bypasses the AOP advice (same as Spring).
3. **Non-public methods are skipped** while `aop.allowed-public-only=true` (default).
4. **Unrelated to Spring `@Transactional`** — no `PlatformTransactionManager` involved; mixed usage must be planned explicitly.
5. **NESTED requires savepoint support** — otherwise `CannotCreateTransactionException`; entering NESTED before the outer transaction touched a connection is a no-op on savepoints and therefore safe.
6. **Suspension is connection isolation** — the outer physical connections stay open; the inner scope runs on its own connection.
7. **One connection per datasource per transaction** — each newly entered datasource enlists one connection under the same xid and settles together with it (a local multi-datasource transaction, not a distributed one).
