```java

@JdbcRepository
public interface DepartmentCallRepository {

    @JdbcMapping(from = "id", to = "var_id", type = Types.VARCHAR)
    @JdbcMapping(from = "deptName", to = "var_dept_name", type = Types.VARCHAR)
    @JdbcCall(value = "sp_department_create", parameters = {":var_id", ":var_dept_name"})
    void callDepartmentCreate(Department department);
}
```

###### _Only supports return values of type: VOID_ ######

| ATTRIBUTE                | TYPE                 | REQUIRED | DEFAULT VALUE            | DESCRIPTION                                                                           |
|--------------------------|----------------------|----------|--------------------------|---------------------------------------------------------------------------------------|
| value                    | String               | YES      |                          | Routine name                                                                          |
| catalog                  | String               | NOT      | ""                       | Catalog where the routine is located                                                  |
| schema                   | String               | NOT      | ""                       | Schema where the routine is located                                                   |
| parameters               | String[]             | NOT      | []                       | Routine parameters                                                                    |
| type                     | CallType             | NOT      | CallType.CALL            | call type: CALL or EXEC                                                               |
| loggeable                | Boolean              | NOT      | FALSE                    | Print information about the method and its result to the console, at the method level |
| parametersNamingStrategy | NamingStrategy.class | NOT      | NoOpNamingStrategy.class | Strategy to convert parameter/column names, overwrites the global configuration       |

###### _parametersNamingStrategy definition_ ######

| CLASS                          | TYPE           | DESCRIPTION                          |
|--------------------------------|----------------|--------------------------------------|
| NoOpNamingStrategy             | NamingStrategy | Without operation                    |
| CamelToSnakeCaseNamingStrategy | NamingStrategy | Convert from camelCase to Snake_case |
| SnakeToCamelCaseNamingStrategy | NamingStrategy | Convert from Snake_case to camelCase |

