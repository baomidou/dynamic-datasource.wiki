# 前言

- MybatisPlus官方Github https://github.com/baomidou/mybatis-plus 。

- MybatisPlus最新版本 <a href="http://mvnrepository.com/artifact/com.baomidou/mybatis-plus" target="_blank"><img src="https://img.shields.io/maven-central/v/com.baomidou/mybatis-plus.svg" ></a> 。

- MybatisPlus官方文档 https://mybatis.plus/ 。

只要引入了mybatisPlus相关jar包，项目自动集成，兼容mybatisPlus 2.x和3.x的版本，并不需要额外配置。

[多数据源与mybatis-Plus2集成示例工程](https://github.com/baomidou/dynamic-datasource-spring-boot-starter/tree/master/samples/mybatisplus2-sample)
[多数据源与mybatis-Plus3集成示例工程](https://github.com/baomidou/dynamic-datasource-spring-boot-starter/tree/master/samples/mybatisplus3-sample)

# 使用方法

1. 项目引入 `mybatis-Plus` 依赖。

```xml
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-boot-starter</artifactId>
    <version>3.4.0</version>
</dependency>
```

2. 使用`DS`注解进行切换数据源。

```java

@Service
@DS("slave")  // 注解在类上统一切换数据源
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements UserService {

    @DS("oracle")  //如果想某个方法特殊处理，请自己用一个方法包裹然后注解在该方法上。
    publid void addUser(User user){
        //do something
        baseMapper.insert(user);
    }
}
```

3. 注意事项。

某些细心的同学发现,在调用mp的一些内置方法的时候始终切换不成功.

原因是 mp内置的ServiceImpl在新增,更改删除方法上自带事物.

解决办法:

1. 重写自己的ServiceImpl 取消所有事物注解。（用的少不推荐，用的地方多推荐）

2. 写自己的service方法,调用baseMapper的方法. 如上面的`addUser`方法。

# 核心源码

> 为什么要单独拿出来说和mybatisPlus的集成？
因为网上实现或者自己写的，都不能在mybatsPlus下工作，因为有层代理。

https://github.com/baomidou/dynamic-datasource-spring-boot-starter/blob/master/src/main/java/com/baomidou/dynamic/datasource/support/DataSourceClassResolver.java