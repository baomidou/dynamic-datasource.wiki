# @DS 不生效排查总表 | @DS Not Working — The Complete Checklist

> 关联 Issue / Related issues: [#770](https://github.com/baomidou/dynamic-datasource/issues/770)、[#649](https://github.com/baomidou/dynamic-datasource/issues/649)、[#674](https://github.com/baomidou/dynamic-datasource/issues/674)、[#266](https://github.com/baomidou/dynamic-datasource/issues/266)、[#122](https://github.com/baomidou/dynamic-datasource/issues/122)、[#166](https://github.com/baomidou/dynamic-datasource/issues/166)、[#740](https://github.com/baomidou/dynamic-datasource/issues/740)、[#663](https://github.com/baomidou/dynamic-datasource/issues/663)

---

## 中文

### 现象

`@DS("xxx")` 标注后 SQL 仍打到默认库（primary），或日志/报错显示"切了但连的库没变"。这是本仓库历史上单类问题最多的投诉（合计 150+ issue）。

### 先看一段日志再排查

`@DS` 生效与否，框架自己有明确日志。把日志级别打开：

```yaml
logging:
  level:
    com.baomidou.dynamic.datasource: debug
```

然后对照：

| 你看到的日志 | 含义 |
| --- | --- |
| `dynamic-datasource switch to the datasource named [slave_1]` | key 已被正确解析，切换动作发生了 |
| `dynamic-datasource switch to the primary datasource` | **没有任何有效 key**，落回了主库 —— 问题出在"key 没压栈" |
| 两条都没有 | 注解所在的方法根本没被 AOP 拦截（见第 1、3 项） |

### 排查清单（按命中率排序，逐项自查）

**1. 调用是否经过 Spring 代理？**

`@DS` 的本质是 Spring AOP 切面。以下调用**不经过代理**，注解形同虚设：

- 同类内部 `this.method()` 自调用 —— 见 [#770](https://github.com/baomidou/dynamic-datasource/issues/770)、[#15](https://github.com/baomidou/dynamic-datasource/issues/15)
- `static` 静态方法、自己 `new` 出来的对象 —— 见 [#649](https://github.com/baomidou/dynamic-datasource/issues/649)
- 工具类没有被 Spring 管理（不是 Bean）

修复：跨 bean 调用；或自注入（`@Autowired private SelfService self;`）后再调；静态工具类改为注入代理 Bean。

**2. 是否已有外层 Spring 事务？**

`@Transactional` 开启的事务会先绑定 primary 的连接，事务中途 `@DS` 换 key 也无法更换已绑定的连接。**事务开启前就必须完成切换**。

详见专页：[@DS 在事务内不切换数据源](DS-Switching-Inside-Transactions)。

**3. 方法的可见性与注解位置**

- 默认 `spring.datasource.dynamic.aop.allowed-public-only=true` 下，**只有 public 方法**会被拦截（[#266](https://github.com/baomidou/dynamic-datasource/issues/266)）。
- 优先加在 **Service 实现类的方法**上；加在接口方法上框架也能识别（会向实现类回查），但有版本与场景限制，详见 [@DS 注解位置与 MyBatis-Plus 实践](DS-Annotation-And-MyBatis-Plus)。
- 类上和方法上同时存在时 **方法优先**；接口/父类的注解可被继承。

**4. 是不是被 MyBatis-Plus 的调用姿势绕过了？**

`lambdaQuery().list()`、`IService` 默认方法、`BaseMapper` 直接调用、ActiveRecord 等场景非常容易踩坑（历史 35+ issue）：

详见专页：[@DS 注解位置与 MyBatis-Plus 实践](DS-Annotation-And-MyBatis-Plus)。

**5. key 是否真实存在？**

- 名字拼写、大小写、**组名规则**（第一个 `_` 之前是组名：`slave_1` 属于 `slave` 组，`@DS("slave")` 切的是组）。
- key 不存在时，**非严格模式会静默回落 primary** —— 这正是"注解写了却一直用主库"的最隐蔽原因。
- 打开严格模式让问题立刻暴露：

```yaml
spring:
  datasource:
    dynamic:
      strict: true   # 未匹配到数据源直接抛 CannotFindDataSourceException，而不是偷偷回落 primary
```

**6. 是否被手动 push 的残留值覆盖？**

代码里 `DynamicDataSourceContextHolder.push("xx")` 后如果异常路径没 `poll()`，当前线程后续的调用会被残留 key 影响（表现为"串库"）。规则：**push 必须与 try/finally + poll 或 clear 配对**。

详见专页：[编程式切换](Programmatic-Switching)。

**7. 是否跨越了线程边界？**

`@Async`、线程池、`CompletableFuture`、`parallelStream` 里执行时，`@DS` 的解析结果**不会传递给子线程**，子线程默认走 primary。

详见专页：[@DS 与线程](DS-And-Threads)。

**8. 时机是否太早？**

`@PostConstruct`、`ApplicationRunner` 早期、Bean 初始化阶段调用时，上游代理/上下文未就绪，可能拿不到切换后的效果（[#122](https://github.com/baomidou/dynamic-datasource/issues/122)）。把切库操作放到业务请求路径中执行。

**9. 单元测试类上标注无效？**

`@DS` 要标注在 **Spring 容器内的 Bean 方法**上。标注在测试类本身不会生效（[#153](https://github.com/baomidou/dynamic-datasource/issues/153)、[#674](https://github.com/baomidou/dynamic-datasource/issues/674)）。

**10. 断点验证**

在业务方法里加一行：

```java
String current = DynamicDataSourceContextHolder.peek();
```

- `null`：注解根本没被拦截（回到第 1、3、4 项）。
- 是期望值但仍连错库：属于第 2 项（连接已被事务绑定）或第 6 项（被残留值影响）。

### 症状 → 最可能原因速查

| 症状 | 最可能原因 |
| --- | --- |
| 一直走 primary，日志无 switch to the datasource | 注解没被拦截（自调用/非 public/非 Bean/被 MP 绕过） |
| 同类内方法调用没切换 | this 自调用，第 1 项 |
| 事务方法内切换无效 | 事务已绑定连接，第 2 项 |
| Controller 链式查询没切换 | MyBatis-Plus 姿势，第 4 项 |
| 偶发串库 | push 残留 / 线程复用，第 6、7 项 |
| 切了但报某表不存在 | key 不在（回落 primary），第 5 项 |

---

## English

### Symptom

SQL keeps hitting the default (primary) datasource although `@DS("xxx")` is present. This is the single largest class of complaints in this repository's history (150+ issues combined).

### Read the log first

Turn on debug logging and check which line appears:

```yaml
logging:
  level:
    com.baomidou.dynamic.datasource: debug
```

| Log line | Meaning |
| --- | --- |
| `switch to the datasource named [slave_1]` | The key was resolved and a switch happened |
| `switch to the primary datasource` | **No effective key** — the problem is "the key never got pushed" |
| Neither line | The annotated method was never intercepted (see items 1 & 3) |

### Checklist (ordered by hit rate)

**1. Does the call go through the Spring proxy?** `this.method()` self-invocation, `static` methods, `new`-ed objects and non-Bean utilities are not advised. Fix by calling across beans, self-injecting, or injecting the proxy.

**2. Is an outer Spring transaction already open?** A `@Transactional` binds the primary connection before `@DS` can switch. See [@DS Not Switching Inside a Transaction](DS-Switching-Inside-Transactions).

**3. Visibility & placement.** Only public methods are advised by default (`aop.allowed-public-only=true`). Prefer the service implementation method; see [@DS placement & MyBatis-Plus](DS-Annotation-And-MyBatis-Plus).

**4. MyBatis-Plus call style.** `lambdaQuery().list()`, `IService` default methods, direct `BaseMapper` calls and ActiveRecord easily bypass the advice. See [@DS placement & MyBatis-Plus](DS-Annotation-And-MyBatis-Plus).

**5. Does the key actually exist?** Mind the group rule (the part before the first `_` is the group name). A missing key silently falls back to primary in non-strict mode — enable `strict: true` to fail fast with `CannotFindDataSourceException`.

**6. Leftover manual `push()`.** A pushed key without a matching `poll()`/`clear()` leaks to subsequent operations on the same thread ("cross-database" symptom). See [Programmatic Switching](Programmatic-Switching).

**7. Thread boundary.** `@Async`, pools, `CompletableFuture`, `parallelStream` do not inherit the context; the child thread falls back to primary. See [@DS and Threads](DS-And-Threads).

**8. Too early.** `@PostConstruct` / early `ApplicationRunner` phases may run before proxying is effective. Do the switch on the request path.

**9. Annotating the test class itself** does nothing — annotate bean methods inside the Spring context.

**10. Verify with a breakpoint:** `DynamicDataSourceContextHolder.peek()` — `null` means no interception; a correct value with the wrong DB means item 2 or 6.

---

## 相关文档 / Further reading

- [@DS 在事务内不切换数据源 | @DS Not Switching Inside a Transaction](DS-Switching-Inside-Transactions)
- [@DS 注解位置与 MyBatis-Plus 实践 | @DS placement & MyBatis-Plus](DS-Annotation-And-MyBatis-Plus)
- [@DS 与线程 | @DS and Threads](DS-And-Threads)
- [编程式切换 | Programmatic Switching](Programmatic-Switching)
- Wiki 首页 / Wiki home: [中文](Home) | [English](Home-English)
