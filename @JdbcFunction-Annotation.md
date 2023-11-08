```java
@JdbcRepository
public interface UserRepository {

  @JdbcFunction(name = "fn_users_get_all")
  Set<User> userGetAll();

  @JdbcFunction(name = "fn_users_get_one")
  Optional<User> userGetOne(@JdbcParam(value = "var_id", type = Types.INTEGER) Long id);

  @JdbcFunction(name = "fn_users_bin_process", outParameters = {
          @OutParameter(value="process1", type = Types.VARCHAR), 
          @OutParameter(value="process2", type = Types.VARCHAR)
  })
  Map<String, Object> userBinProcess();

  @JdbcFunction(name = "fn_users_uuid", outParameters = @OutParameter(value="result", type = Types.VARCHAR))
  String userUUID();

  @JdbcFunction(name = "fn_users_bin_process_naming", outParameters = {
          @OutParameter(value="processOne", type = Types.VARCHAR), 
          @OutParameter(value="processTwo", type = Types.VARCHAR)
  }, parametersNamingStrategy = CamelToSnakeCaseNamingStrategy.class)
  Map<String, Object> userBinProcessNaming();
}
```

###### _Supports return values of type: LIST, SET, MAP, STREAM, OPTIONAL, ARRAY and non-generic custom objects_ ######

- [@JdbcParam annotation](https://github.com/cmeza20/spring-boot-starter-jdbc-repository/wiki/@JdbcParam-annotation)
- [@OutParameter annotation](https://github.com/cmeza20/spring-boot-starter-jdbc-repository/wiki/@OutParameter-annotation)

| ATTRIBUTE                   | TYPE                           | REQUIRED | DEFAULT VALUE       | DESCRIPTION                                                                                                         |
|-----------------------------|--------------------------------|----------|---------------------|---------------------------------------------------------------------------------------------------------------------|
| name                        | String                         | YES      |                     | Function name                                                                                                       |
| catalog                     | String                         | NOT      | ""                  | Catalog where the function is located                                                                               |
| schema                      | String                         | NOT      | ""                  | Schema where the function is located                                                                                |
| inParameterNames            | String[]                       | NOT      | []                  | Not used yet                                                                                                        |
| outParameters               | OutParameter[]                 | NOT      | []                  | Sets the return values                                                                                              |
| rowMapperParameterName      | String                         | NOT      | result              | Name of the resultset, only if necessary                                                                            |
| mapper                      | Class<? extends JdbcRowMapper> | NOT      | JdbcRowMapper.class | Class that extends Jdbc RowMapper, the class can be a bean, otherwise it will be created by its default constructor |
| accessCallParameterMetaData | Boolean                        | NOT      | FALSE               | Specify whether the parameter meta-data for the call should be used. The default is true.                           |
| loggeable                   | Boolean                        | NOT      | FALSE               | Print information about the method and its result to the console, at the method level                               |
| parametersNamingStrategy| NamingStrategy.class| NOT      | NoOpNamingStrategy.class | Strategy to convert parameter/column names, overwrites the global configuration         |

###### _parametersNamingStrategy definition_ ######

| CLASS      | TYPE     |  DESCRIPTION  |
| -----------|----------|---------------|
| NoOpNamingStrategy | NamingStrategy | Without operation |
| CamelToSnakeCaseNamingStrategy| NamingStrategy | Convert from camelCase to Snake_case |
| SnakeToCamelCaseNamingStrategy| NamingStrategy | Convert from Snake_case to camelCase |