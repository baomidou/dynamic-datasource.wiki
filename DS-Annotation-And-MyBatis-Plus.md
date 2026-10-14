# @DS 注解位置与 MyBatis-Plus 实践 | @DS Placement & MyBatis-Plus Call Styles

> 关联 Issue / Related issues: [#259](https://github.com/baomidou/dynamic-datasource/issues/259)、[#104](https://github.com/baomidou/dynamic-datasource/issues/104)、[#344](https://github.com/baomidou/dynamic-datasource/issues/344)、[#355](https://github.com/baomidou/dynamic-datasource/issues/355)、[#25](https://github.com/baomidou/dynamic-datasource/issues/25)、[#59](https://github.com/baomidou/dynamic-datasource/issues/59)、[#207](https://github.com/baomidou/dynamic-datasource/issues/207)、[#337](https://github.com/baomidou/dynamic-datasource/issues/337)、[#709](https://github.com/baomidou/dynamic-datasource/issues/709)、[#73](https://github.com/baomidou/dynamic-datasource/issues/73)、[#633](https://github.com/baomidou/dynamic-datasource/issues/633)、[#589](https://github.com/baomidou/dynamic-datasource/issues/589)

---

## 中文

### 一、@DS 应该加在哪？

**推荐：Service 实现类的方法上。** 维护者 [#259](https://github.com/baomidou/dynamic-datasource/issues/259) 的原话给出三条理由：

1. 底层兼容性——3.2.0 起才解决了大部分"注解加在 Mapper 上"可能发生的异常；
2. Service 才是业务属性的载体，**由它负责决定选哪个库**；
3. 如果确定某个 Mapper 只属于某个数据源，才可以加在 Mapper 上。

**优先级规则**（README 命名约定第 5 条）：

```
代码中主动切换（ContextHolder.push）> 方法上的注解 > 类上的注解
```

接口和父类上声明的 `@DS` 可以被继承。

### 二、MyBatis-Plus 的调用姿势（历史 35+ issue 的重灾区）

`@DS` 依赖 Spring AOP 拦截"**代理上的、带注解的方法**"。MP 的许多便捷 API 恰好绕过了这层：

#### ❌ 错误姿势 1：Controller 直接使用 IService 默认方法

```java
// Controller —— 不会切换！
@GetMapping("/list")
public List<User> list() {
    return userService.list();          // IService 的 default 方法
}
```

`list()`、`getById()`、`lambdaQuery()`、`saveBatch()` 等在 `IService`/`ServiceImpl` 中是以接口 default 方法 / `AbstractChainWrapper` 形式提供的，实际执行路径不在"你注解的实现类方法"上（[#25](https://github.com/baomidou/dynamic-datasource/issues/25)、[#59](https://github.com/baomidou/dynamic-datasource/issues/59)、[#207](https://github.com/baomidou/dynamic-datasource/issues/207)、[#337](https://github.com/baomidou/dynamic-datasource/issues/337)、[#355](https://github.com/baomidou/dynamic-datasource/issues/355)）。

#### ✅ 正确姿势：自定义业务方法 + 注解，方法内自由使用 MP API

```java
@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements UserService {

    // 注解加在你自己声明的 public 方法上，方法内部无论用什么 MP API 都生效
    @Override
    @DS("slave")
    public List<User> selectSlaveUsers() {
        return baseMapper.selectList(null);   // BaseMapper 直调 —— OK
    }

    @Override
    @DS("slave")
    public List<User> selectLambdaSlaveUsers() {
        return this.lambdaQuery().list();     // lambda 链式 —— OK（因为执行入口在这个被代理的方法里）
    }
}
```

> 关键词是**执行入口**：只要走进被 `@DS` 注解的代理方法之后再调用 MP 的任何 API，都处在切换后的上下文里。
> 官方示例见 [mybatisplus3-sample](https://github.com/baomidou/dynamic-datasource-samples/tree/master/spring-boot-4/mybatisplus3-sample) 的 `UserServiceImpl`。

#### ❌ 错误姿势 2：Controller 调 `lambdaQuery()` 却期望切库

```java
// Controller —— 不切换！
public List<User> list() {
    return userService.lambdaQuery().eq(User::getAge, 18).list();
}
```

链式的 `list()` 由 wrapper 执行，未经过你注解的方法（[#709](https://github.com/baomidou/dynamic-datasource/issues/709)）。

#### saveBatch / updateBatchById

MP 3.4+ 中 `ServiceImpl` 的默认批量实现存在类似的绕过路径，官方 sample 选择了自定义实现（[UserServiceImpl#saveBatch](https://github.com/baomidou/dynamic-datasource-samples/blob/master/spring-boot-4/mybatisplus3-sample/src/main/java/com/baomidou/samples/mybatisplus3/service/impl/UserServiceImpl.java)）。建议：**在自定义方法上标 `@DS`，内部调用 `baseMapper.insert/update` 逐条执行**，同理适用于 `updateBatchById`。

#### ActiveRecord 不支持

MP 的 ActiveRecord 模式（`Model` 的 `insert()/selectById()` 等静态/实例方法）不经过 Spring Bean 代理，`@DS` 无法拦截（[#589](https://github.com/baomidou/dynamic-datasource/issues/589)）。用传统 Service + Mapper 方式替代。

#### databaseId 不随切换变化

一个已知限制：`@DS` 切换数据源时，MyBatis 的 `databaseId`（多数据库厂商 XML 方言选择器）不会跟着切换，同一 Mapper 在不同厂商库间切会执行同一份方言（[#563](https://github.com/baomidou/dynamic-datasource/issues/563)、[#718](https://github.com/baomidou/dynamic-datasource/issues/718)）。不同厂商多库建议用不同 Mapper/Service。

### 三、加在 Mapper 上的注意点

- 3.2.0+ 大部分场景可用；低版本会出现 `Invalid bound statement`、注解不识别等异常（[#183](https://github.com/baomidou/dynamic-datasource/issues/183)、[#208](https://github.com/baomidou/dynamic-datasource/issues/208)）。
- 若 Mapper 上的 `@DS` 与外层 Service 的 `@DS` 冲突，以**就近（Mapper 方法）**优先。
- 生产建议仍以 Service 层为主：Mapper 层切库不利于复用与事务规划。

---

## English

### 1. Where should `@DS` go?

**Recommended: the service implementation method.** Maintainer response in [#259](https://github.com/baomidou/dynamic-datasource/issues/259):

1. Compatibility — most pitfalls of annotating mappers were only fixed from 3.2.0 onward;
2. The service layer is where business semantics belong — **it decides which database to use**;
3. Only annotate a mapper when it is certain to belong to one datasource.

**Priority**: `ContextHolder.push` in code > method-level `@DS` > class-level `@DS`. Annotations are inherited from interfaces and superclasses.

### 2. MyBatis-Plus call styles (the 35+ issue hot zone)

`@DS` advises **methods on the Spring proxy that carry the annotation**. Many MP convenience APIs bypass that:

#### ❌ Anti-pattern 1 — calling `IService` default methods directly

`service.list()`, `getById()`, `lambdaQuery()` etc. resolve through interface default methods / chain wrappers, not through your annotated implementation method ([#25](https://github.com/baomidou/dynamic-datasource/issues/25), [#59](https://github.com/baomidou/dynamic-datasource/issues/59), [#207](https://github.com/baomidou/dynamic-datasource/issues/207), [#337](https://github.com/baomidou/dynamic-datasource/issues/337), [#355](https://github.com/baomidou/dynamic-datasource/issues/355)).

#### ✅ Correct — annotate your own business method; use any MP API inside

```java
@Override
@DS("slave")
public List<User> selectSlaveUsers() {
    return this.lambdaQuery().list();   // OK — the execution entry is the advised method
}
```

The keyword is **execution entry**: once execution enters the advised method, every MP call inside stays in the switched context. See the official [mybatisplus3-sample](https://github.com/baomidou/dynamic-datasource-samples/tree/master/spring-boot-4/mybatisplus3-sample).

#### saveBatch / updateBatchById

MP's default batch implementations bypass the advice in the same way; the official sample overrides them. Annotate a custom method with `@DS` and loop `baseMapper.insert/update` inside.

#### ActiveRecord is not supported

`Model` static/instance APIs never pass through the Spring proxy, so `@DS` cannot intercept ([#589](https://github.com/baomidou/dynamic-datasource/issues/589)).

#### `databaseId` does not switch

MyBatis `databaseId` (vendor dialect selector) stays fixed when `@DS` switches ([#563](https://github.com/baomidou/dynamic-datasource/issues/563), [#718](https://github.com/baomidou/dynamic-datasource/issues/718)). Use separate mappers/services for different vendors.

### 3. Annotating mappers

Works on 3.2.0+, but older versions had `Invalid bound statement` and recognition issues. Method-level placement wins over the service-level one. Prefer the service layer for maintainability.

---

## 相关文档 / Further reading

- [@DS 不生效排查总表 | @DS Not Working — The Complete Checklist](DS-Not-Working-Checklist)
- [编程式切换 | Programmatic Switching](Programmatic-Switching)
- Wiki 首页 / Wiki home: [中文](Home) | [English](Home-English)
