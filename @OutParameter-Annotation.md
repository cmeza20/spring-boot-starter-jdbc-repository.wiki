- The @OutParameter annotation defines attributes for the return parameter of the function/procedure.


```java
@JdbcRepository
public interface UserRepository {

  @JdbcProcedure(name = "sp_users_created_at", outParameters = @OutParameter(value = "created_at", type = Types.TIMESTAMP, order = 2))
  Date userCreatedAt(@JdbcParam(value = "var_id") Long id);
}
```


| ATTRIBUTE | TYPE   | REQUIRED | DEFAULT VALUE | DESCRIPTION                                                                                                                                                                     |
|-----------|--------|----------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| value     | String | YES      |               | Parameter name                                                                                                                                                                  |
| type      | int    | YES      |               | See the values in java.sql.Types                                                                                                                                                |
| order     | int    | NOT      | 0             | The order defines the position that the return parameter will have among the input parameters, when indicating a position already occupied, the subsequent parameters are moved |

