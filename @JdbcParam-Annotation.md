- The @JdbcParam annotation defines attributes to the method parameter. 
- If the default annotation is not defined, the name of the parameter will be used.


```java
@JdbcRepository
public interface UserRepository {

  @JdbcQuery(name = "select * from user where id = :userID")
  Optional<User> userByID(@JdbcParam(value = "userID", type = Types.INTEGER) Long id);
}
```


| ATTRIBUTE | TYPE   | REQUIRED | DEFAULT VALUE | DESCRIPTION                                                                                                                     |
|-----------|--------|----------|---------------|---------------------------------------------------------------------------------------------------------------------------------|
| value     | String | YES      |               | Parameter name                                                                                                                  |
| type      | int    | NOT      | Types.NULL    | If the "type" attribute is not defined, the type of the attribute will be taken by reflection, see the values in java.sql.Types |
