```java

@JdbcRepository
public interface EmployeeUpdateRepository {
    
    @JdbcMapping(from = "firstName", to = "fname", type = Types.VARCHAR)
    @JdbcMapping(from = "lastName", to = "lname", type = Types.VARCHAR)
    @JdbcMapping(from = "gender", to = "gen", type = Types.VARCHAR)
    @JdbcMapping(from = "id", to = "employeeId", type = Types.INTEGER)
    @JdbcUpdate(table = "employee", updateSets = {"first_name = :fname", "last_name = :lname", "gender = :gen"}, where = "id = :employeeId")
    int updateWithReturningInt(Employee employee);

    @JdbcUpdate(table = "employee", updateSets = {"first_name = :firstName", "last_name = :lastName", "gender = :gender"}, where = "id = :id", keyColumnNames = "id")
    KeyHolder updateWithReturningHolder(Employee employee);

    @JdbcFromTable(table = "employee", alias = "e")
    @JdbcJoinTable(table = "department", alias = "d", on = "1 = 1")
    @JdbcUpdate(table = "department_employee", alias = "de", updateSets = {"department_id = :deptName"},
            where = "(de.employee_id = e.id) and (de.department_id = d.id) and (e.first_name = :firstName and e.last_name = :lastName)",
            keyColumnNames = {"department_id", "employee_id"})
    KeyHolder updateComplexTwoReturningHolder(String firstName, String lastName, String deptName);

    @JdbcFromTable(table = "employee", alias = "e")
    @JdbcJoinTable(table = "department", alias = "d", on = "1 = 1")
    @JdbcUpdate(table = "department_employee", alias = "de", updateSets = {"department_id = :deptName"},
            where = "(de.employee_id = e.id) and (de.department_id = d.id) and (e.first_name = :firstName and e.last_name = :lastName)",
            keyColumnNames = {"department_id", "employee_id"})
    KeyHolder updateComplexTwoReturningHolder(String firstName, String lastName, String deptName);
}
```

###### _Supports return values of type: VOID, INTEGER, INT, and KEYHOLDER_ ######

| ATTRIBUTE             | TYPE                 | REQUIRED | DEFAULT VALUE            | DESCRIPTION                                                                           |
|-----------------------|----------------------|----------|--------------------------|---------------------------------------------------------------------------------------|
| catalog               | String               | NOT      | ""                       | Catalog where the table is located                                                    |
| schema                | String               | NOT      | ""                       | Schema where the table is located                                                     |
| updateSets            | String[]             | YES      |                          | Key pair, value of the columns to edit, example: name = :customerName                 |
| table                 | String               | YES      |                          | Table name                                                                            |
| alias                 | String               | NOT      | "t"                      | Alias table                                                                           |
| where                 | String               | NOT      | ""                       | Condition of query                                                                    |
| keyColumnNames        | String[]             | NOT      | []                       | Name of keys that KeyHolder will return                                               |
| loggeable             | Boolean              | NOT      | FALSE                    | Print information about the method and its result to the console, at the method level |
| columnsNamingStrategy | NamingStrategy.class | NOT      | NoOpNamingStrategy.class | Strategy to convert parameter/column names, overwrites the global configuration       |

###### _columnsNamingStrategy definition_ ######

| CLASS                          | TYPE           | DESCRIPTION                          |
|--------------------------------|----------------|--------------------------------------|
| NoOpNamingStrategy             | NamingStrategy | Without operation                    |
| CamelToSnakeCaseNamingStrategy | NamingStrategy | Convert from camelCase to Snake_case |
| SnakeToCamelCaseNamingStrategy | NamingStrategy | Convert from Snake_case to camelCase |