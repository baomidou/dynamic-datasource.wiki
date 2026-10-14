# SpEL 动态数据源名 | SpEL-Routed Datasource Keys

> 关联 Issue / Related issues: [#199](https://github.com/baomidou/dynamic-datasource/issues/199)、[#205](https://github.com/baomidou/dynamic-datasource/issues/205)、[#413](https://github.com/baomidou/dynamic-datasource/issues/413)、[#492](https://github.com/baomidou/dynamic-datasource/issues/492)、[#698](https://github.com/baomidou/dynamic-datasource/issues/698)、[#744](https://github.com/baomidou/dynamic-datasource/issues/744)、[#216](https://github.com/baomidou/dynamic-datasource/issues/216)、[#727](https://github.com/baomidou/dynamic-datasource/issues/727)

---

## 中文

### 一、什么时候会走 SpEL？

`@DS` 的值**以 `#` 开头**时，才交给 SpEL 处理器解析；否则按字面量当数据源名（组名/具体名）。

### 二、支持的写法

```java
@DS("#header.ds")          // 从 HTTP 请求头取（内置处理器）
@DS("#session.dsName")     // 从 HTTP Session 取（内置处理器）
@DS("#user.level")         // SpEL：当前方法参数上的属性
@DS("#p0")                 // SpEL：按参数位置（p0 = 第一个参数）
@DS("#dto.dsKey")          // SpEL：参数对象的字段
@DS("@dsLocator.for(#id)") // SpEL：引用 Spring Bean 的方法
```

优先级链：内置的 `DsHeaderProcessor`（`#header`）→ `DsSessionProcessor`（`#session`）→ `DsSpelExpressionProcessor`（其余 `#` 表达式）。你还可以实现 `DsProcessor` 并放到链首扩展自己的前缀。

### 三、常见问题

**Q1：`#user.dsName` 报参数找不到 / 解析成 null？（[#698](https://github.com/baomidou/dynamic-datasource/issues/698)）**

- SpEL 里按**参数名**取值需要编译时保留参数名（`-parameters`，Spring Boot 的 Maven 插件默认开启；纯 javac 场景记得加）。没保留时用 `#p0`、`#a0` 这种位置写法。
- `EL1007E: Property or field 'xxx' cannot be found on null`：表达式的**前置对象**是 null（如 `#user` 本身为 null），检查参数是否为 null。
- 表达式属性写错同样报 `EL1007E`，对照参数类型逐字段核对。

**Q2：表达式解析失败会怎样？**

SpEL 无法解析时会导致本次切换失败——非严格模式最终回落 primary（表现又是"注解不生效"），建议开发环境开 `strict: true` 并及时看日志。

**Q3：`#header.ds` 取不到值时的默认行为？（[#727](https://github.com/baomidou/dynamic-datasource/issues/727)）**

取不到就是 null → 回落 primary。想要"没有 header 就报错"，需要自定义 `DsProcessor` 或在业务入口自行校验；也可以标 `@DS("#header.ds ?: 'master'")` 用 SpEL 的 Elvis 运算符给默认值。

**Q4：Mapper 方法上能用 SpEL 吗？**

SpEL 针对**注解所在方法**的参数求值。Mapper 方法上的 `@DS("#param")` 取的是 mapper 方法参数（可行，但更推荐 Service 层，理由见 [@DS 注解位置与 MyBatis-Plus 实践](DS-Annotation-And-MyBatis-Plus)）。

**Q5：性能如何？[#413](https://github.com/baomidou/dynamic-datasource/issues/413)**

每次调用都会解析表达式（有解析缓存），开销可控；但**高频热路径**可考虑把 key 的计算缓存到 ThreadLocal 或使用自定义处理器避免复杂表达式。

### 四、安全：SpEL 类型引用默认被禁用（CVE-2026-7045）

从 4.6 起，`T(...)` 类型引用与 `new` 构造表达式在数据源 key 解析中**默认被禁止**（防 SpEL 注入 RCE，[#766](https://github.com/baomidou/dynamic-datasource/issues/766)、[#776](https://github.com/baomidou/dynamic-datasource/issues/776)）。确有需要才打开（并理解风险）：

```yaml
spring:
  datasource:
    dynamic:
      aop:
        allowed-spel-type-access: true   # 默认 false，强烈不建议生产开启
```

---

## English

### 1. When does SpEL apply?

Only when the `@DS` value **starts with `#`**; otherwise it is treated as a literal key.

### 2. Supported forms

```java
@DS("#header.ds")          // HTTP header (built-in processor)
@DS("#session.dsName")     // HTTP session (built-in processor)
@DS("#user.level")         // SpEL on a method parameter
@DS("#p0")                 // SpEL by position (p0 = first argument)
@DS("@dsLocator.for(#id)") // SpEL referencing a Spring bean
```

Chain: `DsHeaderProcessor` → `DsSessionProcessor` → `DsSpelExpressionProcessor`; custom `DsProcessor` implementations can be prepended.

### 3. FAQ

**Q1 — Parameter lookup failures / null ([#698](https://github.com/baomidou/dynamic-datasource/issues/698)):** parameter names require `-parameters` at compile time (Boot's plugin enables it; plain javac does not) — otherwise use positional `#p0`. `EL1007E ... cannot be found on null` means the root object is null or the property name is wrong.

**Q2 — Parse failure:** the switch fails; non-strict mode falls back to primary — enable `strict: true` in dev and watch the logs.

**Q3 — Missing header ([#727](https://github.com/baomidou/dynamic-datasource/issues/727)):** resolves to null → primary. Use Elvis (`@DS("#header.ds ?: 'master'")`) or a custom processor to enforce a value.

**Q4 — On mapper methods?** Evaluated against the annotated method's own parameters (works, but the service layer is recommended).

**Q5 — Performance ([#413](https://github.com/baomidou/dynamic-datasource/issues/413)):** expressions are parsed per call (with caching); keep hot paths simple.

### 4. Security — type references disabled by default (CVE-2026-7045)

Since 4.6, `T(...)` and `new` expressions are **blocked** in datasource-key resolution ([#776](https://github.com/baomidou/dynamic-datasource/issues/776)). Re-enable only with full understanding:

```yaml
spring:
  datasource:
    dynamic:
      aop:
        allowed-spel-type-access: true   # default false; NOT recommended in production
```

---

## 相关文档 / Further reading

- [@DS 注解位置与 MyBatis-Plus 实践 | @DS placement & MyBatis-Plus](DS-Annotation-And-MyBatis-Plus)
- [编程式切换 | Programmatic Switching](Programmatic-Switching)
- Wiki 首页 / Wiki home: [中文](Home) | [English](Home-English)
