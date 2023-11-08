```java
@JdbcRepository
public interface UserRepository {

  @JdbcProcedure(name = "sp_users_all")
  List<User> usersList();

  @JdbcProcedure(name = "sp_users_one")
  Optional<User> usersOne(@JdbcParam(value = "var_id") Long id);

  @JdbcProcedure(name = "sp_users_created_at", outParameters = @OutParameter(value = "created_at", type = Types.TIMESTAMP, order = 2))
  Date userCreatedAt(@JdbcParam(value = "var_id") Long id);

  @JdbcProcedure(name = "sp_users_created_at_and_updated_at", outParameters = {
          @OutParameter(value = "created_at", type = Types.TIMESTAMP, order = 2), 
          @OutParameter(value = "updated_at", type = Types.TIMESTAMP, order = 3)
  } )
  Map<String, Object> userCreatedAtAndUpdatedAt(@JdbcParam(value = "var_id") Long id);

  @JdbcProcedure(name = "sp_users_created_at_and_updated_at_with_naming", outParameters = {
          @OutParameter(value = "created_at", type = Types.TIMESTAMP, order = 2), 
          @OutParameter(value = "updated_at", type = Types.TIMESTAMP, order = 3)
  }, parametersNamingStrategy = SnakeToCamelCaseNamingStrategy.class )
  Map<String, Object> userCreatedAtAndUpdatedAtWithNaming(@JdbcParam(value = "var_id") Long id);
}
```

###### _Supports return values of type: LIST, SET, MAP, STREAM, OPTIONAL, ARRAY and non-generic custom objects_ ######

- [@JdbcParam annotation](https://github.com/cmeza20/spring-boot-starter-jdbc-repository/wiki/@JdbcParam-annotation)
- [@OutParameter annotation](https://github.com/cmeza20/spring-boot-starter-jdbc-repository/wiki/@OutParameter-annotation)

| ATTRIBUTE                   | TYPE                           | REQUIRED | DEFAULT VALUE       | DESCRIPTION                                                                                                         |
|-----------------------------|--------------------------------|----------|---------------------|---------------------------------------------------------------------------------------------------------------------|
| name                        | String                         | YES      |                     | Stored Procedure name                                                                                               |
| catalog                     | String                         | NOT      | ""                  | Catalog where the stored procedure is located                                                                       |
| schema                      | String                         | NOT      | ""                  | Schema where the stored procedure is located                                                                        |
| inParameterNames            | String[]                       | NOT      | []                  | Not used yet                                                                                                        |
| outParameters               | OutParameter[]                 | NOT      | []                  | Sets the return values                                                                                              |
| rowMapperParameterName      | String                         | NOT      | result              | Name of the resultset, only if necessary                                                                            |
| mapper                      | Class<? extends JdbcRowMapper> | NOT      | JdbcRowMapper.class | Class that extends Jdbc RowMapper, the class can be a bean, otherwise it will be created by its default constructor |
| accessCallParameterMetaData | Boolean                        | NOT      | FALSE               | Specify whether the parameter meta-data for the call should be used. The default is true.                           |
| loggeable                   | Boolean                        | NOT      | FALSE               | Print information about the method and its result to the console, at the method level                               |
| parametersNamingStrategy | NamingStrategy.class| NOT      | NoOpNamingStrategy.class | Strategy to convert parameter/column names, overwrites the global configuration         |

###### _parametersNamingStrategy definition_ ######

| CLASS      | TYPE     |  DESCRIPTION  |
| -----------|----------|---------------|
| NoOpNamingStrategy | NamingStrategy | Without operation |
| CamelToSnakeCaseNamingStrategy| NamingStrategy | Convert from camelCase to Snake_case |
| SnakeToCamelCaseNamingStrategy| NamingStrategy | Convert from Snake_case to camelCase |