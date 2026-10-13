# @DS 在事务内不切换数据源 | @DS Not Switching Datasource Inside a Transaction

> 关联 Issue / Related issue: [#773](https://github.com/baomidou/dynamic-datasource/issues/773)（Spring Batch）

---

## 中文

### 现象

mapper/服务上标注了 `@DS("其他库")`，但 SQL 仍然打到默认主库，报 `Table 'xxx' doesn't exist` 之类的错误。常见于：

- Spring Batch 的 Step/Tasklet 中调用带 `@DS` 的 mapper
- `@Transactional` 方法内部调用带 `@DS` 的 mapper
- 手动 `TransactionTemplate` / 第三方框架（ShedLock、Batch、Quartz 等）先开了事务再执行 SQL

### 根因

`@DS` 的原理是**在获取连接之前**改变线程上的查找 key（`DynamicDataSourceContextHolder`）。而 Spring 事务的语义是：**一个 `DataSource` 实例在一个事务中只绑定一条连接**。

以 Spring Batch 为例：

1. Step 的 `PlatformTransactionManager` 包装的是 `DynamicRoutingDataSource`。
2. `TaskletStep` 在调用 tasklet **之前**就 `getTransaction()`，此时没有任何 `@DS` 切换发生，`determineDataSource()` 返回主库，主库连接被绑定到线程。
3. tasklet 内 `@DS("starrocks")` 确实换了 key，但 MyBatis 通过 `DataSourceUtils.getConnection()` 发现该 DataSource 已有事务绑定连接，**直接复用主库连接**。中途换 key 无法替换已绑定的连接。

一句话：**事务开启时用的哪个库，整个事务内就是哪个库；`@DS` 必须发生在事务开启之前。**

### 排查清单（@DS 不生效通用原因）

| # | 检查点 | 说明 |
|---|--------|------|
| 1 | 外层是否已有 Spring 事务 | `@Transactional`、编程式事务、Spring Batch/Quartz 等框架先开的事务都会绑定连接 |
| 2 | 调用是否经过代理 | 同类内部方法自调用（this 调用）不走 AOP，`@DS` 不生效 |
| 3 | 注解位置是否是 lambda/匿名类 | `@Bean` 返回 lambda Tasklet 时没有可增强的目标，类上 `@DS` 无处附加 |
| 4 | 是否用了 `@DSTransactional` | 见方案 D；注意外层 Spring 事务仍会持有主库连接，不要与 step 事务叠加 |
| 5 | mapper 接口上的 `@DS` 是否有对应 DS key | key 不存在时非严格模式会静默 fallback 到 primary；可开 `spring.datasource.dynamic.strict=true` 让未匹配直接报错 |

### 解决方案（以 Spring Batch 为例）

**A. Step 不开事务**（最简单，适合 `removeAll()` 这类清理型 tasklet）

```java
@Bean
public Step syncCleanStep(JobRepository jobRepository) {
    // Spring Batch 5 起 tasklet step 允许不传 transactionManager
    return new StepBuilder("syncCleanStep", jobRepository)
            .tasklet(syncCleanTasklet())
            .build();
}
```

无事务时每次 mapper 调用独立取连接，`@DS` 正常切换。

**B. 给 Step 显式指定"目标库"的事务管理器**（step 事务本来就只操作这个库）

```java
@Bean
public Step syncCleanStep(JobRepository jobRepository, DynamicRoutingDataSource routingDataSource) {
    DataSource starrocks = routingDataSource.getDataSource("starrocks");
    return new StepBuilder("syncCleanStep", jobRepository)
            .tasklet(syncCleanTasklet(), new DataSourceTransactionManager(starrocks))
            .build();
}
```

事务从一开始就开在目标库连接上。

**C. 让 `@DS` 发生在事务开启之前**

把 lambda Tasklet 改成 `@Component` 类并标注 `@DS("starrocks")`，保证被 AOP 增强；普通 `@Transactional` 场景同理——`@DS` 必须加在**事务边界的外层**调用点（例如先 `@DS` 的 service 方法里再调 `@Transactional` 的方法），或直接使用 `@DSTransactional`。

**D. 跨多库且需要事务：用 `@DSTransactional` / `LocalTxUtil` 代替 Spring 的 `PlatformTransactionManager`**

框架自身的事务（`ConnectionFactory`）按 **xid + 库名** 缓存每个库一条代理连接，天然支持一个"事务"内切换多库；而单个 Spring 事务对一个 DataSource 只能绑一条连接，做不到这一点。注意：使用 D 时外层不要再叠加 Spring 事务（结合 A）。

---

## English

### Symptom

A mapper/service annotated with `@DS("other-ds")` still executes SQL on the default primary datasource, e.g. `Table 'xxx' doesn't exist`. Commonly seen in:

- Spring Batch step/tasklet calls to `@DS`-annotated mappers
- `@DS` mapper calls inside a `@Transactional` method
- Manual `TransactionTemplate` or third-party frameworks (ShedLock, Batch, Quartz…) that open a transaction before the SQL runs

### Root cause

`@DS` works by changing the thread-local lookup key **before a connection is acquired**. Spring transaction semantics, however, bind **one connection per DataSource instance per transaction**.

In the Spring Batch case:

1. The step's `PlatformTransactionManager` wraps the `DynamicRoutingDataSource`.
2. `TaskletStep` calls `getTransaction()` **before** invoking the tasklet. No `@DS` switch has happened yet, so `determineDataSource()` returns the primary datasource and its connection is bound to the thread.
3. Inside the tasklet, `@DS("starrocks")` does switch the key, but MyBatis goes through `DataSourceUtils.getConnection()`, which reuses the connection already bound to that DataSource. The bound connection cannot be replaced mid-transaction.

In short: **whichever datasource the transaction opened with is the datasource used for the whole transaction — `@DS` must take effect before the transaction starts.**

### Checklist (general reasons `@DS` appears ineffective)

| # | Check | Note |
|---|-------|------|
| 1 | Is there an outer Spring transaction? | `@Transactional`, programmatic TX, or a framework (Spring Batch/Quartz…) that opens a transaction first will bind a connection |
| 2 | Does the call go through the proxy? | Self-invocation (`this.method()`) bypasses AOP, so `@DS` has no effect |
| 3 | Is the annotation on a lambda/anonymous bean? | A `@Bean` returning a lambda tasklet gives the advisor nothing to proxy |
| 4 | Are you using `@DSTransactional`? | See option D; an outer Spring TX still holds the primary connection — don't stack both |
| 5 | Does the `@DS` key actually exist? | A missing key silently falls back to primary in non-strict mode; set `spring.datasource.dynamic.strict=true` to fail fast instead |

### Solutions (Spring Batch example)

**A. No transaction for the step** (simplest, fine for cleanup-style tasklets like `removeAll()`): omit the `transactionManager` — Spring Batch 5 supports transaction-less tasklet steps. Each mapper call then acquires its own connection and `@DS` switching works normally.

**B. Bind the step's transaction to the target datasource** when the step only touches one ds but needs a transaction:

```java
DataSource starrocks = routingDataSource.getDataSource("starrocks");
new DataSourceTransactionManager(starrocks) // pass as the step's transaction manager
```

**C. Make the switch happen before the transaction opens.** Turn the lambda tasklet into a `@Component` class annotated with `@DS("starrocks")` so it is AOP-advised. Same principle for plain `@Transactional`: put `@DS` on the *outer* call boundary, before the transaction begins.

**D. For transactional writes across multiple datasources, use `@DSTransactional` / `LocalTxUtil` instead of Spring's `PlatformTransactionManager`.** The framework's own tx (`ConnectionFactory`) caches one proxied connection **per datasource key** within a transaction — something a single Spring TX bound to one DataSource can never do. Combine with A: don't stack a Spring step transaction on top.

---

## 相关文档 / Further reading

- 官方文档 / Official docs: [中文](https://baomidou.gitee.io/dynamic-datasource-doc/) | [English](https://dynamic-datasource.github.io/dynamic-datasource-doc/en)
- Issue 讨论 / Issue discussion: [#773](https://github.com/baomidou/dynamic-datasource/issues/773)
