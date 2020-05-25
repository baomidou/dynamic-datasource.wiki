1. 多个库的事物如何处理？

一般不能，或者使用集成seata的分布式事务方案。

https://github.com/baomidou/dynamic-datasource-spring-boot-starter/wiki/Integration-With-Seata

2. 是否支持JPA？

不完全支持，受限于JPA底层，你只能在一个controller下切换第一个库，第二个库不能切换。（如有解决办法请联系作者）

3. 空指针异常.

如果看到如下异常,说明使用的是JDK代理. 需要强制配置成cglib代理.

```java

java.lang.IllegalArgumentException: Can not set final java.lang.Class field com.baomidou.mybatisplus.core.override.MybatisMapperProxy.mapperInterface to org.springframework.aop.framework.JdkDynamicAopProxy

java.lang.NullPointerException: null com.baomidou.dynamic.datasource.aop.DynamicDataSourceAnnotationInterceptor.determineDatasource(DynamicDataSourceAnnotationInterceptor.java:63) ~[dynamic-datasource-spring-boot-starter-2.5.4.jar:2.5.4]
```

