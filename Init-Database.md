多数据源支持启动的时候初始化表格数据，每个数据源可以通过配置初始化不同的schema(建表语句) 和data(数据)。

示例： 演示订单，产品，程序启动的时候都需要初始化不同的表和数据。

```shell
src
  main
    resources
      db
        order
          schema.sql
          data.sql
        product
          schema.sql
          data.sql
        user
          schema.sql
          data.sql
```

```yml
spring:
  datasource:
    dynamic:
      primary: order
      datasource:
        order:
          # 基础配置省略...
          schema: db/order/schema.sql # 配置则生效,自动初始化表结构
          data: db/order/data.sql # 配置则生效,自动初始化数据
          continue-on-error: true # 默认true,初始化失败是否继续
          separator: ";" # sql默认分号分隔符，一般无需更改
        product:
          schema: db/product/schema.sql
          data: db/product/data.sql
        user:
          schema: db/user/schema.sql
          data: db/user/data.sql
```

底层用的是PathMatchingResourcePatternResolver扫描文件，所以也同样支持通配符扫描文件，自己探索下吧。

https://www.jianshu.com/p/c714d1d0f533  PathMatchingResourcePatternResolver文章。