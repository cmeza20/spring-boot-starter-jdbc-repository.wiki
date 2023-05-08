```java
@JdbcRepository
public interface UserRepository {

  @JdbcQuery(value = "select * from user")
  List<User> getAll();

  @JdbcQuery(value = "select * from user where id = :id")
  User getOne(Long id);
}
```

###### _Supports return values of type: LIST, SET, MAP, STREAM, OPTIONAL, ARRAY and non-generic custom objects_ ######

| ATTRIBUTE | TYPE                           | REQUIRED | DEFAULT VALUE       | DESCRIPTION                                                                                                         |
|-----------|--------------------------------|----------|---------------------|---------------------------------------------------------------------------------------------------------------------|
| value     | String                         | YES      |                     | Native query                                                                                                        |
| mapper    | Class<? extends JdbcRowMapper> | NOT      | JdbcRowMapper.class | Class that extends Jdbc RowMapper, the class can be a bean, otherwise it will be created by its default constructor |
| loggeable | Boolean                        | NOT      | FALSE               | Print information about the method and its result to the console, at the method level                               |
