示例项目，可直接运行 https://github.com/baomidou/dynamic-datasource-spring-boot-starter/tree/master/samples/quartz-sample

Quartz常常需要独立运行在主业务数据库外,在springboot场景中可以以下面方式运行。

1. 项目引用 `quartz-starter` 。

```xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-quartz</artifactId>
        </dependency>
```

2. 创建SchedulerFactoryBeanCustomizer来配置Quartz的个性化配置。

```yml
spring:
  datasource:
    username: root
    password: 123456
    url: jdbc:mysql://39.108.158.138:3306/quartz
    driver-class-name: com.mysql.cj.jdbc.Driver
```

```java
    @Autowired
    private DataSourceProperties dataSourceProperties;

    @Order(Ordered.HIGHEST_PRECEDENCE)
    @Bean
    public SchedulerFactoryBeanCustomizer schedulerFactoryBeanCustomizer() {
        DataSource dataSource = dataSourceProperties.initializeDataSourceBuilder().build();
        return schedulerFactoryBean -> {
            schedulerFactoryBean.setDataSource(dataSource);
            schedulerFactoryBean.setTransactionManager(new DataSourceTransactionManager(dataSource));
        };
    }
```

DataSource的创建方式有很多种,本示例项目不详细介绍,请自行google或者参考本项目的creator，只要能创建出来DataSource即可。
https://github.com/baomidou/dynamic-datasource-spring-boot-starter/wiki/Manual-Analysis-DataSource
