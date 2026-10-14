# 连接池常见坑与配置指南 | Connection Pool Gotchas

> 关联 Issue / Related issues: [#189](https://github.com/baomidou/dynamic-datasource/issues/189)、[#254](https://github.com/baomidou/dynamic-datasource/issues/254)、[#447](https://github.com/baomidou/dynamic-datasource/issues/447)、[#487](https://github.com/baomidou/dynamic-datasource/issues/487)、[#640](https://github.com/baomidou/dynamic-datasource/issues/640)、[#644](https://github.com/baomidou/dynamic-datasource/issues/644)、[#632](https://github.com/baomidou/dynamic-datasource/issues/632)、[#494](https://github.com/baomidou/dynamic-datasource/issues/494)、[#528](https://github.com/baomidou/dynamic-datasource/issues/528)、[#548](https://github.com/baomidou/dynamic-datasource/issues/548)、[#626](https://github.com/baomidou/dynamic-datasource/issues/626)、[#734](https://github.com/baomidou/dynamic-datasource/issues/734)

---

## 中文

### 一、支持哪些连接池？默认是谁？

按 creator 责任链优先级：**HikariCP（默认）** > Druid > BeeCP > DBCP2 > C3P0 > OracleUCP > Atomikos > JNDI。依赖谁用谁：`import` 了 druid 且显式指定 `type: com.alibaba.druid.pool.DruidDataSource`（或默认解析到 druid）时生效。

想强制指定：`spring.datasource.dynamic.datasource.xxx.type`。

### 二、配置的正确层级（"参数不生效"的第一大来源）

dynamic 下的池参数有**两层**，单数据源优先：

```yaml
spring:
  datasource:
    dynamic:
      # ① 全局默认（对所有数据源生效）
      druid:
        max-wait: 3000
        initial-size: 5
      hikari:
        maximum-pool-size: 20
      datasource:
        master:
          url: jdbc:mysql://...
          # ② 单数据源覆盖全局
          druid:
            max-wait: 5000
```

- ❌ `spring.datasource.druid.*`（这是 `druid-spring-boot-starter` 的配置，dynamic 不读它）；
- ❌ `spring.datasource.hikari.*`（这是 Spring Boot 默认单数据源的配置，dynamic 也不读）；
- ✅ `spring.datasource.dynamic.druid.*` 或 `spring.datasource.dynamic.datasource.<name>.druid.*`。

> 历史 issue 中大量"max-wait 不生效 / Hikari 参数不生效"都属于写错层级（[#189](https://github.com/baomidou/dynamic-datasource/issues/189)、[#254](https://github.com/baomidou/dynamic-datasource/issues/254)、[#447](https://github.com/baomidou/dynamic-datasource/issues/447)、[#418](https://github.com/baomidou/dynamic-datasource/issues/418)）。

### 三、与 `druid-spring-boot-starter` 同时引入时的冲突

druid starter 的 `DruidDataSourceAutoConfigure` 会抢先注册一个默认数据源，与 dynamic 打架（启动报错 / 监控页配置混乱）。官方认可的解法是排除它：

```yaml
spring:
  autoconfigure:
    exclude: com.alibaba.druid.spring.boot.autoconfigure.DruidDataSourceAutoConfigure
```

（[#632](https://github.com/baomidou/dynamic-datasource/issues/632)）

### 四、druid 版本兼容窗口（历史反复爆发的坑）

| dynamic-datasource | druid | 结果 |
| --- | --- | --- |
| ≤ 3.6.1 | 1.2.17+ | ❌ 启动失败（构造方式变化），[#494](https://github.com/baomidou/dynamic-datasource/issues/494)、[#497](https://github.com/baomidou/dynamic-datasource/issues/497)、[#500](https://github.com/baomidou/dynamic-datasource/issues/500)、[#506](https://github.com/baomidou/dynamic-datasource/issues/506) |
| 4.x | 1.2.x（较新） | ✅ |
| 4.2.x | 1.2.22 | ⚠️ autoconfigure 冲突，见上节排除（[#632](https://github.com/baomidou/dynamic-datasource/issues/632)） |

**结论：保持 dynamic-datasource 最新 4.x + 较新 druid，并排除 druid 的 auto-configure。**

### 五、高频参数陷阱

**Druid**

- `max-wait` 默认 **-1（无限等待）**：连接耗尽时请求会一直卡住而不是快速失败（[#231](https://github.com/baomidou/dynamic-datasource/issues/231) 的 `Connection is not available...` 则是 Hikari 的超时文案）。生产建议显式设置。
- `socket-timeout` / `connect-timeout`：druid 1.2.12+ 新增，**默认 10 秒**（[#455](https://github.com/baomidou/dynamic-datasource/issues/455)、[#461](https://github.com/baomidou/dynamic-datasource/issues/461)）——慢查询可能被 10s 掐断，排查网络超时要先看它。
- `wall` 过滤器（SQL 防火墙）：`multi-statement-allow` 等参数要配在 **wall 子块**里，且 `filters` 要包含 `wall`：

```yaml
spring:
  datasource:
    dynamic:
      druid:
        filters: stat,wall
        wall:
          multi-statement-allow: true
```

（[#5](https://github.com/baomidou/dynamic-datasource/issues/5)、[#640](https://github.com/baomidou/dynamic-datasource/issues/640)）

**Hikari**

- `connection-timeout` 默认 30s，池满时冒 `Connection is not available, request timed out after 30001ms`（[#231](https://github.com/baomidou/dynamic-datasource/issues/231)）——先查连接泄漏/池上限，再调参。
- `initialization-fail-timeout: -1`：启动不等待建连（配合"某库暂时连不上不阻塞启动"）。

### 六、监控

**Hikari metrics（actuator/prometheus）**：4.x 提供内置绑定（`DynamicDataSourcePoolMetricsAutoConfiguration`），默认开启，为每个数据源绑定 Micrometer：

```yaml
spring:
  datasource:
    dynamic:
      hikari-metrics:
        enabled: true   # 默认 true
```

历史 issue [#626](https://github.com/baomidou/dynamic-datasource/issues/626)、[#734](https://github.com/baomidou/dynamic-datasource/issues/734)（Hikari 指标采集不到）在 4.x 已解决；老版本请升级。

**Druid 监控页（stat-view-servlet）**：dynamic 不自动注册 druid 的监控 Servlet，需要自行注册（或保留 druid starter 的监控配置），常见问题"监控页 404/登录名"（[#34](https://github.com/baomidou/dynamic-datasource/issues/34)、[#154](https://github.com/baomidou/dynamic-datasource/issues/154)、[#184](https://github.com/baomidou/dynamic-datasource/issues/184)、[#443](https://github.com/baomidou/dynamic-datasource/issues/443)）按文档站《Druid 集成》处理：

```java
@Bean
public ServletRegistrationBean<StatViewServlet> druidStatView() {
    ServletRegistrationBean<StatViewServlet> bean =
            new ServletRegistrationBean<>(new StatViewServlet(), "/druid/*");
    bean.addInitParameter("loginUsername", "admin");
    bean.addInitParameter("loginPassword", "admin");
    return bean;
}
```

---

## English

### 1. Supported pools & default

Creator chain priority: **HikariCP (default)** > Druid > BeeCP > DBCP2 > C3P0 > OracleUCP > Atomikos > JNDI. Force a pool per datasource via `type`.

### 2. The correct config levels (top source of "parameter has no effect")

```yaml
spring:
  datasource:
    dynamic:
      druid:            # ① global defaults for all datasources
        max-wait: 3000
      datasource:
        master:
          druid:        # ② per-datasource override
            max-wait: 5000
```

`spring.datasource.druid.*` and `spring.datasource.hikari.*` are **not read** by this framework (they belong to the standalone starters / Boot's single-datasource auto-config).

### 3. Coexisting with `druid-spring-boot-starter`

Exclude its auto-configuration to avoid it racing with dynamic-datasource:

```yaml
spring:
  autoconfigure:
    exclude: com.alibaba.druid.spring.boot.autoconfigure.DruidDataSourceAutoConfigure
```

### 4. Druid compatibility window

dynamic-datasource ≤3.6.1 breaks with druid 1.2.17+ (fixed in 4.0.0); druid 1.2.22 needs the exclusion above. Rule: latest 4.x + recent druid.

### 5. Parameter traps

- Druid `max-wait` defaults to **-1 (wait forever)** — set it explicitly. `socket-timeout`/`connect-timeout` default to **10s** since druid 1.2.12. `wall.filter` options (e.g. `multi-statement-allow`) go under the `wall` block with `filters: stat,wall`.
- Hikari `connection-timeout` defaults to 30s; `initialization-fail-timeout: -1` skips the startup connection attempt.

### 6. Monitoring

- **Hikari metrics**: built-in from 4.x (`hikari-metrics.enabled`, default true) — binds Micrometer per datasource; historical issues [#626](https://github.com/baomidou/dynamic-datasource/issues/626)/[#734](https://github.com/baomidou/dynamic-datasource/issues/734) are solved by upgrading.
- **Druid stat-view-servlet**: must be registered manually (the framework does not do it); see the docs site for the integration guide.

---

## 相关文档 / Further reading

- [启动报错速查 | Startup Errors](Startup-Errors)
- [@DS 不生效排查总表 | @DS Not Working — The Complete Checklist](DS-Not-Working-Checklist)
- Wiki 首页 / Wiki home: [中文](Home) | [English](Home-English)
