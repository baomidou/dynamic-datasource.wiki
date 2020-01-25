只要引入了mybatisPlus相关jar包，项目自动集成。 

兼容mybatisPlus 2.x和3.x的版本。

只要注解在mybatisPlus的serviceImpl上即可完成mp内置方法切换。

```java
// 注解在类上统一切换数据源，
@Service
@DS("slave")
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements UserService {


    //如果想某个方法特殊处理，请自己用一个方法包裹然后注解在该方法上。
    @DS("oracle")
    publid void addUser(User user){
        //todo something
        baseMapper.insert(user);
    }
}
```

某些细心的同学发现,在调用mp的一些方法的时候始终切换不成功.

原因是 mp内置的ServiceImpl在新增,更改删除方法上自带事物.

解决办法:

1. 重写自己的ServiceImpl 取消所有事物注解.

2. 写自己的service方法,调用baseMapper的方法. 如上面的`addUser`方法