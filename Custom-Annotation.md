从3.2.0版本开始支持自定义注解。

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

如上则可定义一个指定切换到slave库的注解，以后只需要在需要切换到slave库的方法和类上加``@Slave``即可