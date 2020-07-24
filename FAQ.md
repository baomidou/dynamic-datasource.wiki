# 为什么我切换数据源失败了？

### 1.检查是否开启了spring的事务，如`@Transactional`,如有则会导致切换失败。

原因： spring开启事务后会维护一个ConnectionHolder，保证在整个事务下，都是用同一个数据库连接。

本程序是基于aop来实现的多数据源的切换，市面暂无成熟可靠的支持原生spring事务的方案，如果有请联系我或这届贡献代码或进群与我探讨。

**解决方案：**

1. 如果你只有几个数据源且需要强一致的数据源，请自行查阅资料 **多数据源事务** 进行手动配置。

2. 推荐使用集成seata的分布式事务方案，详细示例及文档，现阶段是seata1.0.0近期会升级到seata1.2.0。
https://github.com/baomidou/dynamic-datasource-spring-boot-starter/wiki/Integration-With-Seata

### 2.内部调用导致切换数据源失败。

查看以下示例回答 外部调用 `userservice.test1()` 能在执行到 `test2()` 切换到second数据源吗？  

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

```

答案：**！！！不能不能不能！！！！**

解决方法:

1. 通常有test2（）提到另外一个service,单独调用。

2. 注册自己再进行调用。（如下）

```java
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

# 程序抛出IllegalArgumentException，是什么问题？

如果看到如下异常,说明使用的是JDK代理. 需要强制配置成cglib代理.

```java
java.lang.IllegalArgumentException: Can not set final java.lang.Class field com.baomidou.mybatisplus.core.override.MybatisMapperProxy.mapperInterface 
to org.springframework.aop.framework.JdkDynamicAopProxy
```

绝大部分springboot都无需手动配置，如果遇到以上问题可以强制手动配置下，也可以进群反馈什么配置环境会是jdk代理而不是cglib代理。

```yml
spring:
  aop:
    proxy-target-class: true
    auto: true
```

# shiro 引起的AOP失效
在shiro框架中(UserRealm)使用@Autowire 注入的类, 缓存注解和事务注解都失效。  
```
@Component
public class UserRealm extends AuthorizingRealm {
    @Lazy
    @Autowired
    private IUserService userService;
	//... 省略其他无关的内容
}
```


解决方法:  
1.在Shiro框架中注入Bean时, 不使用@Autowire, 使用ApplicationContextRegister.getBean()方法,手动注入bean. 保证该方法只有在程序完全启动运行时,才被注入  
2.使用@Autowire+@Lazy注解,设置注入到Shiro框架的Bean延时加载(即在第一次使用的时候加载)

失败原因:  
在spring初始化bean的阶段中,大致上分为三段: BeanFactoryPostProcessor -> BeanPostProcessor -> Bean   
这三种都是单例bean. 只不过会按照这个优先级进行初始化, shiro引起AOP失效的原因: ShiroFilterFactoryBean 是一个 BeanPostProcessor ,  
比普通的单例Bean都优先加载, 所以他依赖注入的bean都无法正确的进行切面  

ShiroFilterFactoryBean 实际的依赖情况:  
ShiroFilterFactoryBean ->  SecurityManager -> UserRealm -> IUserService

IUserService依赖的其他 service 也会失效
IUserService-> MenuService -> RoleService 
*** 

# 初始化失效
初始化包括: @PostConstruct 注解, InitializingBean接口, 自定义init-method

```java
@Component
public class MyConfiguration {
    @Resource
    private UserMapper userMapper;
    @DS("slave")
    @PostConstruct
    public void init(){
        // 无法选择正确的数据源
        userMapper.selectById(1);
    }
}
```

解决方法：监听容器启动完成事件, 在容器完成后做初始化
```java
@Component
public class MyConfiguration {
    @DS("slave")
    @EventListener
    public void onApplicationEvent(ContextRefreshedEvent event) {
        // 成功选择正确的数据源
        userMapper.selectById(1);
    }
}
```

有兴趣的朋友可以查看spring源码的这个方法 : `org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory#initializeBean(java.lang.String, java.lang.Object, org.springframework.beans.factory.support.RootBeanDefinition)`  
在初始化完成后, bean 进入增强阶段, 所以这个阶段的任何AOP都是无效的

***


# dbType not support

```properties
# 打开PSCache，并且指定每个连接上PSCache的大小（防火墙这一块一定不能开，sqlite不支持，会导致奇怪的异常）
spring.datasource.poolPreparedStatements=true
spring.datasource.maxPoolPreparedStatementPerConnectionSize=20
# 配置监控统计拦截的filters，去掉后监控界面sql无法统计，'wall'用于防火墙去掉
spring.datasource.filters=stat,log4j
# 通过connectProperties属性来打开mergeSql功能；慢SQL记录
spring.datasource.connectionProperties=druid.stat.mergeSql=true;druid.stat.slowSqlMillis=5000
# 合并多个DruidDataSource的监控数据
spring.datasource.useGlobalDataSourceStat=true
```

https://gitee.com/baomidou/dynamic-datasource-spring-boot-starter/issues/I1NLER

https://juejin.im/post/5f0bf9935188252e703ac64d
