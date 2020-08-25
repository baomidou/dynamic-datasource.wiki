# 前言

如果觉得默认的DS注解难看，或者自己就固定几个数据源想自己命名等需求。

从3.2.0版本开始支持自定义注解。

# 使用方法

1. 需要自己定义一个注解并继承自DS。

```java
import com.baomidou.dynamic.datasource.annotation.DS;

import java.lang.annotation.*;

@Target({ElementType.TYPE, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Documented
@DS("slave")
public @interface Slave {
}
```

2. 注解在需要切换数据源的方法上。

```java

@Service
public class UserServiceImpl implements UserService {

    @Slave
    public List selectAll() {
      return  jdbcTemplate.queryForList("select * from user");
    }
}
```