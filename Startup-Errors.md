# 启动报错速查 | Startup Errors — Quick Reference

> 关联 Issue / Related issues: [#49](https://github.com/baomidou/dynamic-datasource/issues/49)、[#88](https://github.com/baomidou/dynamic-datasource/issues/88)、[#141](https://github.com/baomidou/dynamic-datasource/issues/141)、[#146](https://github.com/baomidou/dynamic-datasource/issues/146)、[#148](https://github.com/baomidou/dynamic-datasource/issues/148)、[#186](https://github.com/baomidou/dynamic-datasource/issues/186)、[#332](https://github.com/baomidou/dynamic-datasource/issues/332)、[#518](https://github.com/baomidou/dynamic-datasource/issues/518)、[#632](https://github.com/baomidou/dynamic-datasource/issues/632)、[#741](https://github.com/baomidou/dynamic-datasource/issues/741)

---

## 中文

启动失败类问题占历史 issue 的 6%，以下是按报错文案索引的速查表。**排查心法：先看完整堆栈最底部的第一个 `Caused by:`**，那才是真实原因。

### 1. `Failed to determine a suitable driver class` / `'url' attribute is not specified`

Spring Boot 认为你要走"默认单数据源"装配，但没找到可用的 url/driver。按以下顺序检查：

1. **数据源是否真的在 `spring.datasource.dynamic.datasource` 之下？**（不少案例是漏了一层或拼错了前缀，导致 dynamic 拿到的清单为空）
2. **`spring.datasource.dynamic.enabled` 是否被设成了 `false`？**（关闭后框架不再接管）
3. **是否同时引入了 `druid-spring-boot-starter`？** 它的 `DruidDataSourceAutoConfigure` 会抢先创建默认数据源，与 dynamic 冲突。官方建议排除：

```yaml
spring:
  autoconfigure:
    exclude: com.alibaba.druid.spring.boot.autoconfigure.DruidDataSourceAutoConfigure
```

4. **配置文件是否真的被打包/加载？** 多模块项目里 yml 未落入运行 jar、profile 未激活都会造成"本地好好的，打包就找不到 url"（[#193](https://github.com/baomidou/dynamic-datasource/issues/193)）。

> 另一种常见情况：想只留一个 `master`，却把 url 配在了老的 `spring.datasource.url`（不在 dynamic 下），框架无从加载。

### 2. `dynamic-datasource Please check the setting of primary`（旧版本）/ `CannotFindDataSourceException: can not find primary datasource`（新版本）

`primary` 指向的数据源/组不存在。检查：

- `spring.datasource.dynamic.primary` 的值是否与某个数据源键**完全一致**（含组名规则：`slave_1`、`slave_2` 属于组 `slave`，若 `primary: slave` 则命中组）。
- 数据源清单是否为空（结合第 1 条自查）。
- 多环境 profile 是否覆盖丢失。
- 参考 [#141](https://github.com/baomidou/dynamic-datasource/issues/141)、[#146](https://github.com/baomidou/dynamic-datasource/issues/146)、[#148](https://github.com/baomidou/dynamic-datasource/issues/148)、[#341](https://github.com/baomidou/dynamic-datasource/issues/341)。

### 3. `CannotFindDataSourceException: could not find a datasource named xxx`

`strict: true` 下的正确报错——你切换的 key 不存在。见 [@DS 不生效排查总表](DS-Not-Working-Checklist) 第 5 项。

### 4. `enabled P6SPY ,however without p6spy dependency` / `enabled ALIBABA SEATA,however without seata dependency`

开了开关却没加依赖。补依赖，或关闭开关：

```yaml
spring:
  datasource:
    dynamic:
      p6spy: false
      seata: false
```

### 5. `NoClassDefFoundError: io/seata/rm/datasource/SeataDataSourceProxy` 等同类错误

启动期加载了 Seata 相关类但依赖缺失（[#332](https://github.com/baomidou/dynamic-datasource/issues/332)）。同第 4 条处理；若确实需要 Seata，按 README「事务支持-Seata」配置。

### 6. `java.lang.ArrayStoreException: sun.reflect.annotation.TypeNotPresentExceptionProxy`

典型症状：**Spring Boot 3 项目用了 Boot 2 的 starter 产物**（或反之），注解里引用的类在新 JDK/新 Boot 下不存在（[#518](https://github.com/baomidou/dynamic-datasource/issues/518)、[#524](https://github.com/baomidou/dynamic-datasource/issues/524)）。

按 Spring Boot 大版本选择对应 starter 产物：

| Spring Boot | 依赖 artifactId |
| --- | --- |
| 1.5.x / 2.x | `dynamic-datasource-spring-boot-starter` |
| 3.x（JDK 17+） | `dynamic-datasource-spring-boot3-starter` |
| 4.x | `dynamic-datasource-spring-boot4-starter` |

### 7. druid 版本兼容窗口

- **3.6.1 及更早**版本与 **druid 1.2.17+** 不兼容（构造方式变化），启动即失败；修复在 4.0.0（[#494](https://github.com/baomidou/dynamic-datasource/issues/494)、[#497](https://github.com/baomidou/dynamic-datasource/issues/497)、[#500](https://github.com/baomidou/dynamic-datasource/issues/500)、[#506](https://github.com/baomidou/dynamic-datasource/issues/506)）。
- druid 1.2.22 起 `DruidDataSourceAutoConfigure` 行为变化导致的冲突，按第 1 条第 3 点排除（[#632](https://github.com/baomidou/dynamic-datasource/issues/632)）。
- **结论：保持 dynamic-datasource 4.x + 较新 druid。**

### 8. `Property 'sqlSessionFactory' or 'sqlSessionTemplate' are required`

这不是框架自身报错，而是 MyBatis(-Plus) 装配问题在接入多数据源后暴露：确认 mybatis(-plus) starter 与 Spring Boot 大版本匹配、容器中只存在一个 `SqlSessionFactory`、Mapper 扫描配置正确（[#69](https://github.com/baomidou/dynamic-datasource/issues/69)、[#280](https://github.com/baomidou/dynamic-datasource/issues/280)、[#722](https://github.com/baomidou/dynamic-datasource/issues/722)）。

### 9. 启动时某个库连不上，整个应用起不来

框架默认在启动期创建所有数据源。若希望"连不上不阻塞启动"：

- **`lazy: true`**：数据源延迟到首次使用时创建，启动期完全不建池；
- 池层面放宽：Hikari `initialization-fail-timeout: -1`（不等待建连）；Druid `fail-fast: false` + `initial-size: 0`。

注意：`lazy: true` 只把错误推迟到首次使用，生产上仍应保证配置正确（[#186](https://github.com/baomidou/dynamic-datasource/issues/186)、[#242](https://github.com/baomidou/dynamic-datasource/issues/242)、[#311](https://github.com/baomidou/dynamic-datasource/issues/311)、[#349](https://github.com/baomidou/dynamic-datasource/issues/349)）。

### 10. 启动日志理解

| 日志 | 含义 |
| --- | --- |
| `dynamic-datasource initial loaded [N] datasource,primary datasource named [master]` | 正常 |
| `initial loaded [0] datasource,Please add your primary datasource or check your configuration` | 数据源清单为空——回第 1 条 |
| `dynamic-datasource start closing ....` + `all closed success,bye` | 正常关闭流程的日志，不是错误 |

---

## English

Startup failures are ~6% of all history issues. Indexed by the error message; **always read the bottom-most `Caused by:` first**.

**1. `Failed to determine a suitable driver class` / `'url' attribute is not specified`** — check: (a) datasources really under `spring.datasource.dynamic.datasource`; (b) `spring.datasource.dynamic.enabled` not `false`; (c) when `druid-spring-boot-starter` is also present, exclude `com.alibaba.druid.spring.boot.autoconfigure.DruidDataSourceAutoConfigure`; (d) multi-module packaging actually includes the yml (profile/packaging issues).

**2. `Please check the setting of primary` (old) / `CannotFindDataSourceException` (new)** — the `primary` key does not match any datasource/group (mind the group rule). See [#141](https://github.com/baomidou/dynamic-datasource/issues/141), [#146](https://github.com/baomidou/dynamic-datasource/issues/146), [#341](https://github.com/baomidou/dynamic-datasource/issues/341).

**3. `could not find a datasource named xxx`** — the intended error under `strict: true`; see the checklist page.

**4. `enabled P6SPY/SEATA, however without dependency`** — add the dependency or turn the switch off.

**5. `NoClassDefFoundError: ...SeataDataSourceProxy`** — Seata classes referenced without the dependency ([#332](https://github.com/baomidou/dynamic-datasource/issues/332)).

**6. `ArrayStoreException: TypeNotPresentExceptionProxy`** — wrong starter for your Spring Boot generation. Match artifact to boot version: Boot 2 → `-starter`, Boot 3 (JDK17+) → `-spring-boot3-starter`, Boot 4 → `-spring-boot4-starter`.

**7. Druid compatibility window** — dynamic-datasource ≤3.6.1 is incompatible with druid 1.2.17+ (fixed in 4.0.0); druid 1.2.22 changed `DruidDataSourceAutoConfigure` — exclude it. Rule of thumb: latest 4.x + recent druid.

**8. `Property 'sqlSessionFactory' or 'sqlSessionTemplate' are required`** — a MyBatis(-Plus) wiring issue surfacing after adding multiple datasources: matching starter generation, exactly one `SqlSessionFactory`, correct mapper scan.

**9. One unreachable DB blocks startup** — use `lazy: true` (datasources created on first use), or relax at pool level (Hikari `initialization-fail-timeout: -1`, Druid `fail-fast: false` + `initial-size: 0`). `lazy` only postpones the error — fix the configuration.

**10. Log lines to know** — `initial loaded [N]... primary datasource named [master]` is healthy; `[0] datasource` means empty list; `start closing .... all closed success,bye` is the normal shutdown, not an error.

---

## 相关文档 / Further reading

- [@DS 不生效排查总表 | @DS Not Working — The Complete Checklist](DS-Not-Working-Checklist)
- [连接池常见坑 | Connection Pool Gotchas](Connection-Pool-Gotchas)
- Wiki 首页 / Wiki home: [中文](Home) | [English](Home-English)
