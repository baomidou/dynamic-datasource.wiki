# 动态添加与删除数据源 | Adding & Removing Datasources at Runtime

> 关联 Issue / Related issues: [#92](https://github.com/baomidou/dynamic-datasource/issues/92)、[#107](https://github.com/baomidou/dynamic-datasource/issues/107)、[#233](https://github.com/baomidou/dynamic-datasource/issues/233)、[#263](https://github.com/baomidou/dynamic-datasource/issues/263)、[#275](https://github.com/baomidou/dynamic-datasource/issues/275)、[#302](https://github.com/baomidou/dynamic-datasource/issues/302)、[#309](https://github.com/baomidou/dynamic-datasource/issues/309)、[#479](https://github.com/baomidou/dynamic-datasource/issues/479)、[#534](https://github.com/baomidou/dynamic-datasource/issues/534)、[#578](https://github.com/baomidou/dynamic-datasource/issues/578)、[#614](https://github.com/baomidou/dynamic-datasource/issues/614)、[#637](https://github.com/baomidou/dynamic-datasource/issues/637)

---

## 中文

### 添加数据源（运行时）

核心入口：`DynamicRoutingDataSource#addDataSource(name, dataSource)`。推荐用 `DefaultDataSourceCreator` 创建池，让连接池创建走统一责任链（自动应用全局配置、加密、初始化脚本等）：

```java
@Autowired
private DynamicRoutingDataSource routingDataSource;
@Autowired
private DefaultDataSourceCreator dataSourceCreator;

public void addTenantDataSource(String tenantId, String url, String username, String password) {
    DataSourceProperty property = new DataSourceProperty();
    property.setPoolName("tenant_" + tenantId);
    property.setUrl(url);
    property.setUsername(username);
    property.setPassword(password);
    // property 会走 creator 责任链，变成一个初始化完成的真实连接池
    routingDataSource.addDataSource(property.getPoolName(), dataSourceCreator.createDataSource(property));
}
```

> 直接 `new HikariDataSource(...)` 也能 add，但会绕过全局配置、`ENC()` 解密、初始化脚本等 creator 能力，不建议。

### 删除数据源

```java
routingDataSource.removeDataSource("tenant_abc");
```

删除时的行为（源码语义）：

| 行为 | 说明 |
| --- | --- |
| primary 不可删 | 删除 primary 直接抛 `RuntimeException: could not remove primary datasource` |
| 池会被真实关闭 | 不是只从 Map 摘除；老 issue 中"删了池没关、Oracle session 堆积"已由此解决（[#275](https://github.com/baomidou/dynamic-datasource/issues/275)、[#637](https://github.com/baomidou/dynamic-datasource/issues/637)） |
| `grace-destroy: true` | 关闭前等待活跃连接（至多约 10s），适合线上流量未完全排空的场景 |
| 组联动 | 名字含 `_` 的数据源会同步从组内移除；**组删空后组本身也会被清理**（避免空组路由异常） |

### 从引导库加载数据源清单

让"数据源清单"本身存库、启动时读取：继承 `AbstractJdbcDataSourceProvider`，返回 `Map<String, DataSourceProperty>`（[#107](https://github.com/baomidou/dynamic-datasource/issues/107)、[#302](https://github.com/baomidou/dynamic-datasource/issues/302)）。

### 常见问题

**Q1：集群/多实例部署，是不是每台机器都要 add？**

是。`addDataSource` 只作用于**当前 JVM**（[#233](https://github.com/baomidou/dynamic-datasource/issues/233)）。常见方案：

- 每台实例启动时从同一个来源（引导库 / 配置中心）加载全量清单；
- 管理操作通过 MQ/发布订阅广播到所有实例；
- 让数据源配置走配置中心刷新（框架本身不内置刷新，需要自己接）。

**Q2：引导库里没数据时启动就报错？**

自定义 provider 返回 `null` / 空 Map 在旧版本会 NPE（[#302](https://github.com/baomidou/dynamic-datasource/issues/302)）。当前版本已兼容 `null`（启动后只有空清单 + 警告日志）。自定义 provider 时仍建议对空结果做兜底。

**Q3：运行中重复 add 同名数据源？**

**同名会替换**：旧池会被关闭，新池生效（`addDataSource` 内部 `put` 后 close 旧的）。可用于"换库不停机"的滚动切换。

**Q4：想在关闭应用时优雅下线？**

```yaml
spring:
  datasource:
    dynamic:
      grace-destroy: true   # 关闭时等待活跃连接释放再销毁
```

（[#578](https://github.com/baomidou/dynamic-datasource/issues/578)、[#614](https://github.com/baomidou/dynamic-datasource/issues/614)）

**Q5：add/remove 和正在执行的请求冲突怎么办？**

两个方法都是 `synchronized` 的，路由侧对"删除瞬间的并发读"也做了空值防护（不会把 `null` 连接交给调用方）。业务上仍建议：remove 之前先摘流量（如从 LB 摘除），避免其请求路由到已删除的 key。

---

## English

### Adding at runtime

Core entry: `DynamicRoutingDataSource#addDataSource(name, dataSource)`. Prefer creating the pool via `DefaultDataSourceCreator` so the unified creator chain applies global config, `ENC()` decryption and init scripts:

```java
DataSourceProperty property = new DataSourceProperty();
property.setPoolName("tenant_" + tenantId);
property.setUrl(url);
// ...
routingDataSource.addDataSource(property.getPoolName(), dataSourceCreator.createDataSource(property));
```

`new HikariDataSource(...)` also works but bypasses the creator capabilities.

### Removing

`removeDataSource(name)` — the primary cannot be removed (throws); the pool is **really closed** (fixing the historical session-leak complaints); `grace-destroy: true` waits for active connections (up to ~10s); datasources with `_` are removed from their group and empty groups are cleaned up too.

### Loading the inventory from a bootstrap DB

Extend `AbstractJdbcDataSourceProvider` and return `Map<String, DataSourceProperty>`.

### FAQ

**Q1 — Multi-instance clusters:** `addDataSource` affects only the current JVM ([#233](https://github.com/baomidou/dynamic-datasource/issues/233)). Load the inventory on every instance at startup, or broadcast management operations via MQ/config center.

**Q2 — Empty bootstrap table:** older versions NPE'd on a null provider result ([#302](https://github.com/baomidou/dynamic-datasource/issues/302)); current versions tolerate `null`. Still return an empty map defensively.

**Q3 — Re-adding the same name:** replaces and closes the old pool — usable for seamless datasource swaps.

**Q4 — Graceful shutdown:** `spring.datasource.dynamic.grace-destroy: true`.

**Q5 — Concurrency:** both methods are `synchronized` and routing protects against the racing removal; business-wise, drain traffic before removing a key.

---

## 相关文档 / Further reading

- [编程式切换 | Programmatic Switching](Programmatic-Switching)
- [启动报错速查 | Startup Errors](Startup-Errors)
- Wiki 首页 / Wiki home: [中文](Home) | [English](Home-English)
