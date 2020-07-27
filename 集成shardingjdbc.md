# shardingjdbc的配置
见官网, 支持只有一个shardingjdbc数据源下的所有配置方式

# 动态数据源配置
## 自定义 DynamicDataSourceProvider 
springboot-shardingjdbc-starter 对于启用主从的情况会注册不同的数据源  
如果没有在sharingjdbc中启用主从配置,   则使用 @Resource(name = "shardingDataSource")

```
@Resource
    private DynamicDataSourceProperties properties;
    /**
     * 未使用分片, 脱敏的名称(默认): shardingDataSource
     * shardingjdbc使用了主从: masterSlaveDataSource
     * 这里我们假设在shardingjdbc中配置了主从
     */
    @Lazy
    @Resource(name = "masterSlaveDataSource")
    AbstractDataSourceAdapter shardingDataSource;

    @Bean
    public DynamicDataSourceProvider dynamicDataSourceProvider() {
        Map<String, DataSourceProperty> datasourceMap = properties.getDatasource();
        return new AbstractDataSourceProvider() {
            @Override
            public Map<String, DataSource> loadDataSources() {
                Map<String, DataSource> dataSourceMap = createDataSourceMap(datasourceMap);
                dataSourceMap.put("sharding", shardingDataSource);
                // 将 shardingjdbc 管理的数据源也交给动态数据源管理
                // dataSourceMap.putAll(shardingDataSource.getDataSourceMap());
                return dataSourceMap;
            }
        };
    }
```

# 设置首选项
```
 /**
     * 将动态数据源设置为首选的
     * 当spring存在多个数据源时, 自动注入的是首选的对象
     * 设置为主要的数据源之后，就可以支持shardingjdbc原生的配置方式了
     * @return
     */
    @Primary
    @Bean
    public DataSource dataSource(DynamicDataSourceProvider dynamicDataSourceProvider) {
        DynamicRoutingDataSource dataSource = new DynamicRoutingDataSource();
        dataSource.setPrimary(properties.getPrimary());
        dataSource.setStrict(properties.getStrict());
        dataSource.setStrategy(properties.getStrategy());
        dataSource.setProvider(dynamicDataSourceProvider);
        dataSource.setP6spy(properties.getP6spy());
        dataSource.setSeata(properties.getSeata());
        return dataSource;
    }
```

数据源首选项的含义: 当spring容器中存在多个对象, 只需要注入一个对象时,  注入首选项

***

目前支持的配置方式:
- dynamic-ds
    - shardingjdbc(Sharding-ds) # 只支持一个
         - shardingjdbc-master
         - shardingjdbc-shardinga
    - log_a(Druid)
    - log_b(Druid)
    - custom(Hikari)

