```java
public class DemoController {

    @Autowired
    private DataSource DataSource;

    @PostMapping("/addDs")
    public void add(){
        DynamicDatasource dynamicDatasource=(DynamicDatasource) datasource;
        dynamicDatasource.addDataSource(ds,someDatasource);
    }
}
```