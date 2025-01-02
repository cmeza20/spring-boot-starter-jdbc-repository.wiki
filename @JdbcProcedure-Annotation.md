```java

@JdbcRepository
public interface EmployeeProcedureRepository {

    @JdbcMapping(from = "gender", to = "var_gender", type = Types.VARCHAR)
    @JdbcProcedure(name = "sp_employees_count_by_gender_with_out_parameter", outParameters = @Parameter(value = "result", type = Types.INTEGER))
    Integer procedureEmployeeCountByGenderWithOutParameter(String gender);

    @JdbcMapping(from = "gender", to = "var_gender", type = Types.VARCHAR)
    @JdbcProcedure(name = "sp_employees_by_gender")
    List<Employee> procedureEmployeesByGenderWithCursor(String gender);

    @JdbcProcedure(name = "sp_employees_by_id")
    Optional<Employee> procedureEmployeeByIdWithCursor(@JdbcParam("id") Integer id);
}
```

###### _Supports return values of type: LIST, SET, MAP, STREAM, OPTIONAL, ARRAY and non-generic custom objects_ ######

- [@JdbcParam annotation](https://github.com/cmeza20/spring-boot-starter-jdbc-repository/wiki/@JdbcParam-annotation)
- [@Parameter annotation](https://github.com/cmeza20/spring-boot-starter-jdbc-repository/wiki/@Parameter-annotation)

| ATTRIBUTE                   | TYPE                           | REQUIRED | DEFAULT VALUE            | DESCRIPTION                                                                                                         |
|-----------------------------|--------------------------------|----------|--------------------------|---------------------------------------------------------------------------------------------------------------------|
| name                        | String                         | YES      |                          | Stored Procedure name                                                                                               |
| catalog                     | String                         | NOT      | ""                       | Catalog where the stored procedure is located                                                                       |
| schema                      | String                         | NOT      | ""                       | Schema where the stored procedure is located                                                                        |
| inParameterNames            | String[]                       | NOT      | []                       | Not used yet                                                                                                        |
| outParameters               | Parameter[]                    | NOT      | []                       | Sets the return values                                                                                              |
| rowMapperParameterName      | String                         | NOT      | result                   | Name of the resultset, only if necessary                                                                            |
| mapper                      | Class<? extends JdbcRowMapper> | NOT      | JdbcRowMapper.class      | Class that extends Jdbc RowMapper, the class can be a bean, otherwise it will be created by its default constructor |
| accessCallParameterMetaData | Boolean                        | NOT      | FALSE                    | Specify whether the parameter meta-data for the call should be used. The default is true.                           |
| loggeable                   | Boolean                        | NOT      | FALSE                    | Print information about the method and its result to the console, at the method level                               |
| parametersNamingStrategy    | NamingStrategy.class           | NOT      | NoOpNamingStrategy.class | Strategy to convert parameter/column names, overwrites the global configuration                                     |

###### _parametersNamingStrategy definition_ ######

| CLASS                          | TYPE           | DESCRIPTION                          |
|--------------------------------|----------------|--------------------------------------|
| NoOpNamingStrategy             | NamingStrategy | Without operation                    |
| CamelToSnakeCaseNamingStrategy | NamingStrategy | Convert from camelCase to Snake_case |
| SnakeToCamelCaseNamingStrategy | NamingStrategy | Convert from Snake_case to camelCase |

###### @Procedure not supported for Postgres, use @Call