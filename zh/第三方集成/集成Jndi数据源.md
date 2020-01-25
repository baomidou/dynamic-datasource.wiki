在某些场景我们的数据源来源于jndi，开启使用十分方便。

```yaml
spring:
  datasource:
    dynamic:
      master:
        jndi_name: xxx #只要配置即表示启用。
```