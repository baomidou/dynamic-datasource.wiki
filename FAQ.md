1. IllegalArgumentException.

如果看到如下异常,说明使用的是JDK代理. 需要强制配置成cglib代理.

```java
java.lang.IllegalArgumentException: Can not set final java.lang.Class field com.baomidou.mybatisplus.core.override.MybatisMapperProxy.mapperInterface to org.springframework.aop.framework.JdkDynamicAopProxy
```

绝大部分springboot都无需手动配置，如果遇到以上问题可以强制手动配置下，也可以进群反馈什么配置环境会是jdk代理而不是cglib代理。

```yml
spring:
  aop:
    proxy-target-class: true
    auto: true
```

2. 不能切换数据源？
大部分是因为内部调用，请通过其他途径学习aop知识。

```java
public UserService {

    @DS("first")
    public void test1() {
        // do something
         test2();
    }

    @DS("second")
    public void test2() {
        // do something
    }
}

// 外部调用userservice.test1()能在执行test2()切换到second数据源吗？  ！！！不能不能不能！！！！
// 解决方法通常有test2（）提到另外一个service去或者注册自己

public UserService {

prvate UserService userService;

    @DS("first")
    public void test1() {
        // do something
         userService.test2();
    }

    @DS("second")
    public void test2() {
        // do something
    }
}

```

3. 多个库的事物如何处理？

原生不支持，只支持使用集成seata的分布式事务方案。

https://github.com/baomidou/dynamic-datasource-spring-boot-starter/wiki/Integration-With-Seata
