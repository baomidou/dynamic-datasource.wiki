# 读写分离与负载均衡 | Read-Write Splitting & Load Balancing

> 关联 Issue / Related issues: [#20](https://github.com/baomidou/dynamic-datasource/issues/20)、[#35](https://github.com/baomidou/dynamic-datasource/issues/35)、[#108](https://github.com/baomidou/dynamic-datasource/issues/108)、[#128](https://github.com/baomidou/dynamic-datasource/issues/128)、[#142](https://github.com/baomidou/dynamic-datasource/issues/142)、[#177](https://github.com/baomidou/dynamic-datasource/issues/177)、[#190](https://github.com/baomidou/dynamic-datasource/issues/190)、[#294](https://github.com/baomidou/dynamic-datasource/issues/294)、[#361](https://github.com/baomidou/dynamic-datasource/issues/361)、[#478](https://github.com/baomidou/dynamic-datasource/issues/478)、[#574](https://github.com/baomidou/dynamic-datasource/issues/574)、[#687](https://github.com/baomidou/dynamic-datasource/issues/687)、[#690](https://github.com/baomidou/dynamic-datasource/issues/690)、[#790](https://github.com/baomidou/dynamic-datasource/issues/790)

---

## 中文

### 一、三种实现方式

| 方式 | 适用场景 | 机制 |
| --- | --- | --- |
| `@DS("slave")` 显式注解 | 想精确控制每一次查询走哪 | AOP 切面 |
| `MasterSlaveAutoRoutingPlugin` | 纯读写分离、不想改代码 | MyBatis 拦截器：`SELECT` 自动走 `slave`，其余自动走 `master` |
| 与 ShardingSphere 组合 | 同时需要分库分表 | ShardingSphere 管分片，dynamic 管多数据源（注意不要双重路由，见下） |

### 二、MasterSlaveAutoRoutingPlugin 用法

注册成一个 Spring Bean 即可被 MyBatis(-Plus) 的自动装配收集进 `SqlSessionFactory`：

```java
@Bean
public MasterSlaveAutoRoutingPlugin masterSlaveAutoRoutingPlugin() {
    return new MasterSlaveAutoRoutingPlugin();
}
```

数据源命名约定：插件固定使用 **`master` / `slave`** 两个 key——若使用 `master_1`、`slave_1`、`slave_2`，`slave` 组内的多库按 `strategy` 负载均衡。

行为要点：

- `SELECT` → `slave`（组）；`INSERT/UPDATE/DELETE` → `master`（组）——**增删改不可能路由到从库**，这是设计约束（[#687](https://github.com/baomidou/dynamic-datasource/issues/687)）；
- 位于 Spring 事务内时，事务连接已绑定（通常是主库），插件切换不会改变已绑定的连接——**事务内读写都走同一库**，天然规避"事务内读写不一致"；
- 只在 MyBatis 层生效；`JdbcTemplate` 等其他访问方式不受把控。

### 三、组与负载均衡

```yaml
spring:
  datasource:
    dynamic:
      strategy: com.baomidou.dynamic.datasource.strategy.LoadBalanceDynamicDataSourceStrategy  # 默认，轮询
      datasource:
        master:
          url: jdbc:mysql://master-host:3306/db
        slave_1:
          url: jdbc:mysql://slave1-host:3306/db
        slave_2:
          url: jdbc:mysql://slave2-host:3306/db
```

- 组名规则：第一个 `_` 之前的部分（`slave_1` → `slave` 组），`@DS("slave")` 路由到组，由策略决策具体成员；
- 内置策略：`LoadBalanceDynamicDataSourceStrategy`（轮询，默认）、`RandomDynamicDataSourceStrategy`（随机）；
- 自定义策略：实现 `DynamicDataSourceStrategy` 并配置 `strategy` 指向你的类。

### 四、常见问题

**Q1：从库宕机了会自动切到其他从库/主库吗？**

**不自动。** 框架没有内置故障转移（failover 提案见 [#84](https://github.com/baomidou/dynamic-datasource/issues/84)、[#108](https://github.com/baomidou/dynamic-datasource/issues/108)、[#790](https://github.com/baomidou/dynamic-datasource/issues/790)）。可选的自研路径：自定义 `DynamicDataSourceStrategy`，在挑选成员时探测可用性并跳过不可用者。

**Q2：写后马上读，主从延迟怎么办？**

框架不做延迟判断（[#361](https://github.com/baomidou/dynamic-datasource/issues/361)）。业务侧常见做法：写后需要强一致的读，在同一事务/显式 `@DS("master")` 中完成；或引入外部组件（如 ShardingSphere 的 `HintManager`/分布式一致性方案）。

**Q3：多主多从如何配？**

`master_1`、`master_2` 本身就是 `master` 组，同名规则（[#128](https://github.com/baomidou/dynamic-datasource/issues/128)）。写入端如果也想负载均衡，`@DS("master")` + 策略即可；但要自行评估多主写入的冲突。

**Q4：显式 `@DS("slave")` 后做写操作报错？**

说明你确实把 DELETE/UPDATE 路由到了只读从库（[#190](https://github.com/baomidou/dynamic-datasource/issues/190)）。这正是插件模式的优势：写语句永远走主库。

**Q5：为什么我的 `@DS("slave")` 没生效 / 读写分离无效？**

先按 [@DS 不生效排查总表](DS-Not-Working-Checklist) 排查；插件模式额外检查：插件 Bean 是否注册、是否走了 MyBatis（非 JdbcTemplate）。

**Q6：与 ShardingSphere 一起用时读写分离配谁？**

**不要双重配置**：要么 ShardingSphere 负责读写分离（dynamic 只做多数据源），要么用本框架的插件（[#314](https://github.com/baomidou/dynamic-datasource/issues/314)、[#690](https://github.com/baomidou/dynamic-datasource/issues/690)、[#719](https://github.com/baomidou/dynamic-datasource/issues/719)）。

---

## English

### 1. Three ways to do it

| Way | Use when | Mechanism |
| --- | --- | --- |
| Explicit `@DS("slave")` | Per-query control | AOP advice |
| `MasterSlaveAutoRoutingPlugin` | Pure read-write splitting, no code changes | MyBatis interceptor: `SELECT` → `slave`, everything else → `master` |
| Combined with ShardingSphere | Sharding needed too | ShardingSphere shards; dynamic-datasource routes (never double-route) |

### 2. The plugin

Register a bean:

```java
@Bean
public MasterSlaveAutoRoutingPlugin masterSlaveAutoRoutingPlugin() {
    return new MasterSlaveAutoRoutingPlugin();
}
```

Fixed keys: **`master` / `slave`**. Name members `master_1`, `slave_1`, `slave_2` (group rule) to get group load balancing.

Key behaviors: writes can never hit a replica (by design, [#687](https://github.com/baomidou/dynamic-datasource/issues/687)); inside a Spring transaction the bound connection wins, so reads & writes stay on the same DB; it only works at the MyBatis layer (not `JdbcTemplate`).

### 3. Groups & load balancing

`strategy: ...LoadBalanceDynamicDataSourceStrategy` (round-robin, default) or `RandomDynamicDataSourceStrategy`; implement `DynamicDataSourceStrategy` for custom algorithms.

### 4. FAQ

**Q1 — Automatic failover when a replica dies?** No built-in failover ([#84](https://github.com/baomidou/dynamic-datasource/issues/84), [#108](https://github.com/baomidou/dynamic-datasource/issues/108), [#790](https://github.com/baomidou/dynamic-datasource/issues/790)). A custom `DynamicDataSourceStrategy` can probe and skip unreachable members.

**Q2 — Replication lag on read-after-write?** No lag detection ([#361](https://github.com/baomidou/dynamic-datasource/issues/361)); route consistent reads to master explicitly.

**Q3 — Multi-master?** `master_1`/`master_2` form the `master` group; load balancing works, but multi-master write conflicts are your responsibility.

**Q4 — Write on a read-only replica errors?** You routed writes to a replica ([#190](https://github.com/baomidou/dynamic-datasource/issues/190)); the plugin avoids this by design.

**Q5 — Splitting "doesn't work"?** See the checklist page; for the plugin also verify the bean and that traffic goes through MyBatis.

**Q6 — With ShardingSphere?** Configure read-write splitting in exactly one place, never both ([#314](https://github.com/baomidou/dynamic-datasource/issues/314), [#690](https://github.com/baomidou/dynamic-datasource/issues/690)).

---

## 相关文档 / Further reading

- [@DS 不生效排查总表 | @DS Not Working — The Complete Checklist](DS-Not-Working-Checklist)
- [动态增删数据源 | Adding & Removing Datasources at Runtime](Dynamic-Add-Remove-Datasource)
- Wiki 首页 / Wiki home: [中文](Home) | [English](Home-English)
