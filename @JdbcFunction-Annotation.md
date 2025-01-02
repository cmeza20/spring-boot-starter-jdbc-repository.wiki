```java

@JdbcRepository
public interface EmployeeFunctionRepository {

    @JdbcMapping(from = "numberOne", to = "var_number_one", type = Types.DOUBLE)
    @JdbcMapping(from = "numberTwo", to = "var_number_two", type = Types.DOUBLE)
    @JdbcFunction(name = "fn_sum_of_numbers_with_out_parameter", outParameters = @Parameter(value = "result", type = Types.DOUBLE))
    Double functionSumWithOutParameter(Double numberOne, Double numberTwo);

    @JdbcMapping(from = "numberOne", to = "var_number_one", type = Types.DOUBLE)
    @JdbcMapping(from = "numberTwo", to = "var_number_two", type = Types.DOUBLE)
    @JdbcFunction(name = "fn_multiplication_of_numbers_with_return")
    Double functionMultiplicationWithReturn(Double numberOne, Double numberTwo);

    @JdbcMapping(from = "gender", to = "var_gender", type = Types.VARCHAR)
    @JdbcFunction(name = "fn_employees_by_gender")
    List<Employee> functionEmployeesByGenderWithCursor(String gender);

    @JdbcMapping(from = "id", to = "var_id", type = Types.INTEGER)
    @JdbcFunction(name = "fn_employee_names_by_id_with_out_parameters", outParameters = {
            @Parameter(value = "out_first_name", type = Types.VARCHAR),
            @Parameter(value = "out_last_name", type = Types.VARCHAR)
    })
    Map<String, Object> functionEmployeeNamesWithOutParameters(Integer id);

    @JdbcMapping(from = "firstName", to = "var_first_name", type = Types.VARCHAR)
    @JdbcMapping(from = "lastName", to = "var_last_name", type = Types.VARCHAR)
    @JdbcMapping(from = "gender", to = "var_gender", type = Types.VARCHAR)
    @JdbcFunction(name = "fn_employees_by_object")
    Optional<Employee> functionEmployeesByObjectWithCursor(Employee employee);
}
```

###### _Supports return values of type: LIST, SET, MAP, STREAM, OPTIONAL, ARRAY and non-generic custom objects_ ######

- [@JdbcParam annotation](https://github.com/cmeza20/spring-boot-starter-jdbc-repository/wiki/@JdbcParam-annotation)
- [@Parameter annotation](https://github.com/cmeza20/spring-boot-starter-jdbc-repository/wiki/@Parameter-annotation)

| ATTRIBUTE                   | TYPE                           | REQUIRED | DEFAULT VALUE            | DESCRIPTION                                                                                                         |
|-----------------------------|--------------------------------|----------|--------------------------|---------------------------------------------------------------------------------------------------------------------|
| name                        | String                         | YES      |                          | Function name                                                                                                       |
| catalog                     | String                         | NOT      | ""                       | Catalog where the function is located                                                                               |
| schema                      | String                         | NOT      | ""                       | Schema where the function is located                                                                                |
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