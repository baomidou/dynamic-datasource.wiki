使用正则匹配或spel表达式来切换数据源来指定符合匹配规则的数据源。

所谓实现性功能表示初步功能开发完毕，但后期很可能会有方法或构建方式的调整，也会有一些BUG存在。

想要体验该功能只需要手动注入DynamicDataSourceConfigure，进行如下配置。

```java
@Configuration
public class DynamicConfiguration {
    @Bean
    public DynamicDataSourceConfigure dynamicDataSourceConfigure() {
        return DynamicDataSourceConfigure.config()
                .regexMatchers("com.baomidou.samples.nest.service.impl.*select.*", "mysql")
                .regexMatchers("com.baomidou.samples.nest.service.impl.*find.*", "oracle")
                .expressionMatchers("execution(* com.baomidou.samples.nest.service.impl.*.select*(..))", "mysql");
    }
}
```

欢迎反馈问题。