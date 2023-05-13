```java
@JdbcRepository
public interface UserRepository {

  //Count query is automatically generated
  @JdbcPagination(value = "select * from user")
  JdbcPage<User> getAll(JdbcPageRequest pageRequest);

  //Count query is set in annotation
  @JdbcPagination(value = "select * from user", countQuery = "select count(1) from user")
  JdbcPage<User> getAll2(JdbcPageRequest pageRequest);
}
```

###### _It only supports return value of type: JdbcPage_ ######

| ATTRIBUTE  | TYPE                           | REQUIRED | DEFAULT VALUE       | DESCRIPTION                                                                                                         |
|------------|--------------------------------|----------|---------------------|---------------------------------------------------------------------------------------------------------------------|
| value      | String                         | YES      |                     | Native query                                                                                                        |
| countQuery | String                         | NOT      | ""                  | By default it generates a count query from the original query, otherwise a custom value can be set                  |
| mapper     | Class<? extends JdbcRowMapper> | NOT      | JdbcRowMapper.class | Class that extends Jdbc RowMapper, the class can be a bean, otherwise it will be created by its default constructor |
| loggeable  | Boolean                        | NOT      | FALSE               | Print information about the method and its result to the console, at the method level                               |

#### Parameter type: JdbcPageRequest is optional ####
| STATIC METHOD                                    | DESCRIPTION                                                                         |
|--------------------------------------------------|-------------------------------------------------------------------------------------|
| JdbcPageRequest.ofPage(int page, int size)       | Set current page and number of results, example JdbcPageRequest.ofPage(1, 10)       |
| JdbcPageRequest.ofBounds(long offset, int limit) | Set query bounds, offset and total bound, example JdbcPageRequest.ofBounds(10, 100) |

#### Supported databases
- PostgresSQL
- SQLServer
- Oracle
- MySQL
- Informix