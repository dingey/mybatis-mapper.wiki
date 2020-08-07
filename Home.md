## mybatis CRUD通用方法支持

## 继承BaseMapper即可使用get/list/insert/update等方法
```
public interface SomeMapper extends BaseMapper<Some> {
}
```

##轻量级基于mybatis注解@InsertProvider/@UpdateProvider/@SelectProvider实现的。
若需要spring自动配置可集成mybatis-mapper-spring-starter