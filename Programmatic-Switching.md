# 编程式切换数据源 | Programmatic Datasource Switching

> 关联 Issue / Related issues: [#30](https://github.com/baomidou/dynamic-datasource/issues/30)、[#191](https://github.com/baomidou/dynamic-datasource/issues/191)、[#192](https://github.com/baomidou/dynamic-datasource/issues/192)、[#696](https://github.com/baomidou/dynamic-datasource/issues/696)、[#740](https://github.com/baomidou/dynamic-datasource/issues/740)、[#36](https://github.com/baomidou/dynamic-datasource/issues/36)、[#619](https://github.com/baomidou/dynamic-datasource/issues/619)、[#203](https://github.com/baomidou/dynamic-datasource/issues/203)

---

## 中文

### 适用场景

- 无法使用注解：静态上下文、第三方框架回调、动态 key 逻辑复杂；
- 需要在一次请求中对**同一个 Mapper 方法**先后操作多个库（[#696](https://github.com/baomidou/dynamic-datasource/issues/696)）;
- 需要在拦截器/过滤器中统一切换（多租户）。

### 核心 API

`com.baomidou.dynamic.datasource.toolkit.DynamicDataSourceContextHolder`：

| 方法 | 语义 |
| --- | --- |
| `push(String ds)` | 将 key 压入当前线程的**栈**（不是简单替换，支持嵌套） |
| `peek()` | 查看栈顶 key；未切换时为 `null` |
| `poll()` | 弹出栈顶；栈空时自动清理 ThreadLocal |
| `clear()` | 强制清空 ThreadLocal（异常兜底用） |

**栈语义**（设计注释原文）：`ServiceA >>> ServiceB >>> ServiceC` 逐级切换形成调用链，后进先出——所以"切到 B 之后调用切到 C 的方法，C 方法结束后自动回到 B"。

### 标准用法（try/finally 三件套）

```java
public void doWithSlave() {
    DynamicDataSourceContextHolder.push("slave");
    try {
        // ... 业务 SQL / Mapper 调用
    } finally {
        DynamicDataSourceContextHolder.poll();   // 必须执行
    }
}
```

> 这是**硬性要求**：任何异常路径下漏掉 `poll()` 都会把 key 残留在（复用的）线程上，造成后续请求串库。

### 优先级关系

```
手动 push（本页） > 方法上的 @DS > 类上的 @DS > primary
```

注解方法的 `push/poll` 由切面自动完成；你在注解方法内部手动 push 会叠加在栈上，方法返回后自动回退到注解的 key。

### 常见问题

**Q1：为什么连续切换两次同一个 Mapper 不生效？**

因为一次切换覆盖了整段代码，如果两次操作代码上写在一起而没有在两个"执行边界"分别切换，第二次不会"自动"发生。正确做法：每个操作前分别 push/poll（或各自调用不同注解方法）（[#192](https://github.com/baomidou/dynamic-datasource/issues/192)、[#696](https://github.com/baomidou/dynamic-datasource/issues/696)）。

**Q2：push 了一个不存在的 key 会怎样？**

非严格模式静默回落 primary；`strict: true` 时抛 `CannotFindDataSourceException`。建议开发环境开 strict。

**Q3：`peek()` 什么时候为 null？**

从未切换过（或已全部 poll/clear）时。可用于判断"当前是否处于切换态"（[#203](https://github.com/baomidou/dynamic-datasource/issues/203)）。

**Q4：如何获取"当前实际使用"的数据源对象？**

```java
@Autowired
private DynamicRoutingDataSource routingDataSource;

String key = DynamicDataSourceContextHolder.peek();        // null 表示 primary
DataSource ds = routingDataSource.getDataSource(key);
```

注意组名返回的是组，需要由策略挑选具体成员。

**Q5：如何判断某个数据源是否存在？**

```java
boolean exists = routingDataSource.getDataSources().containsKey("slave_1")
        || routingDataSource.getGroupDataSources().containsKey("slave");
```

（[#36](https://github.com/baomidou/dynamic-datasource/issues/36)）

**Q6：如何获取当前库的数据库类型（用于方言判断）？**

先 `peek()` 拿 key，再取 `DataSource`，用连接元数据判断（[#619](https://github.com/baomidou/dynamic-datasource/issues/619)）：

```java
try (Connection conn = routingDataSource.getDataSource(key).getConnection()) {
    String product = conn.getMetaData().getDatabaseProductName();
}
```

**Q7：多租户在 Filter 里 push，之后要做什么？**

Filter 的 `finally` 里必须 `poll()`（或 `clear()`）；同时注意异步链路拿不到（见 [@DS 与线程](DS-And-Threads)）。

---

## English

### When to use

- Annotation not possible (static contexts, framework callbacks, complex key logic);
- The same mapper method must hit **multiple databases** within one request ([#696](https://github.com/baomidou/dynamic-datasource/issues/696));
- A filter/interceptor performs the switch centrally (multi-tenancy).

### Core API — `DynamicDataSourceContextHolder`

| Method | Semantics |
| --- | --- |
| `push(String ds)` | Push the key onto the current thread's **stack** (nesting supported) |
| `peek()` | Current top key; `null` when never switched |
| `poll()` | Pop the top; clears the ThreadLocal when the stack empties |
| `clear()` | Force-clear the ThreadLocal (exception fallback) |

Stack semantics: `ServiceA >>> ServiceB >>> ServiceC` nesting works LIFO — when the inner method returns, the previous key is automatically restored.

### Canonical usage

```java
DynamicDataSourceContextHolder.push("slave");
try {
    // ... business SQL
} finally {
    DynamicDataSourceContextHolder.poll();   // MANDATORY
}
```

Any exception path missing the `poll()` leaves the key on a reused thread and causes cross-DB bugs.

### Priority

`Manual push > method @DS > class @DS > primary`. A manual push inside an advised method stacks on top and is restored when the method returns.

### FAQ

**Q1 — Why doesn't switching twice for the same mapper work?** A switch covers the code that runs inside it; do a fresh push/poll around each operation ([#192](https://github.com/baomidou/dynamic-datasource/issues/192), [#696](https://github.com/baomidou/dynamic-datasource/issues/696)).

**Q2 — Pushing a nonexistent key?** Silent fallback to primary, or `CannotFindDataSourceException` under `strict: true`.

**Q3 — When is `peek()` null?** When no switch is active (never pushed, or all popped/cleared).

**Q4 — How to get the current `DataSource`?**

```java
String key = DynamicDataSourceContextHolder.peek();
DataSource ds = routingDataSource.getDataSource(key);
```

A group key returns the group, resolved by the strategy.

**Q5 — Existence check:**

```java
routingDataSource.getDataSources().containsKey("slave_1")
  || routingDataSource.getGroupDataSources().containsKey("slave");
```

**Q6 — Current database vendor:** `peek()` → `getDataSource(key)` → `conn.getMetaData().getDatabaseProductName()`.

**Q7 — Filter-based push:** always `poll()`/`clear()` in the filter's `finally`; remember async paths lose the context ([@DS and Threads](DS-And-Threads)).

---

## 相关文档 / Further reading

- [@DS 与线程 | @DS and Threads](DS-And-Threads)
- [动态增删数据源 | Adding & Removing Datasources at Runtime](Dynamic-Add-Remove-Datasource)
- [@DS 不生效排查总表 | @DS Not Working — The Complete Checklist](DS-Not-Working-Checklist)
- Wiki 首页 / Wiki home: [中文](Home) | [English](Home-English)
