```java

@JdbcRepository
public interface EmployeeRawUpdateRepository {

    @JdbcMapping(from = "firstName", to = "fname", type = Types.VARCHAR)
    @JdbcMapping(from = "lastName", to = "lname", type = Types.VARCHAR)
    @JdbcMapping(from = "gender", to = "gen", type = Types.VARCHAR)
    @JdbcMapping(from = "id", to = "employeeId", type = Types.INTEGER)
    @JdbcRawUpdate("update sch_test.employee set first_name = :fname, last_name = :lname, gender = :gen " +
            "where id = :employeeId")
    int updateWithReturningInt(Employee employee);

    @JdbcRawUpdate(value = "update sch_test.employee set first_name = :firstName, last_name = :lastName, gender = :gender " +
            "where id = :id", keyColumnNames = "id")
    KeyHolder updateWithReturningHolder(Employee employee);

    @JdbcRawUpdate(value = "update sch_test.department_employee de set department_id = :departmentId from sch_test.employee e " +
            "where de.employee_id = e.id and e.first_name = :firstName and e.last_name = :lastName",
            keyColumnNames = {"department_id", "employee_id"})
    KeyHolder updateComplexReturningHolder(String firstName, String lastName, String departmentId);

    @JdbcRawUpdate(value = "update sch_test.department_employee de set department_id = :deptName " +
            "from sch_test.employee e inner join sch_test.department d on (1=1) " +
            "where (de.employee_id = e.id) and (de.department_id = d.id) and (e.first_name = :firstName and e.last_name = :lastName)",
            keyColumnNames = {"department_id", "employee_id"})
    KeyHolder updateComplexTwoReturningHolder(String firstName, String lastName, String deptName);
}
```

###### _Supports return values of type: VOID, INTEGER, INT, and KEYHOLDER_ ######

| ATTRIBUTE             | TYPE                 | REQUIRED | DEFAULT VALUE            | DESCRIPTION                                                                           |
|-----------------------|----------------------|----------|--------------------------|---------------------------------------------------------------------------------------|
| value                 | String               | YES      |                          | Native update query                                                                   |
| keyColumnNames        | String[]             | NOT      | []                       | Name of keys that KeyHolder will return                                               |
| loggeable             | Boolean              | NOT      | FALSE                    | Print information about the method and its result to the console, at the method level |
| columnsNamingStrategy | NamingStrategy.class | NOT      | NoOpNamingStrategy.class | Strategy to convert parameter/column names, overwrites the global configuration       |

###### _columnsNamingStrategy definition_ ######

| CLASS                          | TYPE           | DESCRIPTION                          |
|--------------------------------|----------------|--------------------------------------|
| NoOpNamingStrategy             | NamingStrategy | Without operation                    |
| CamelToSnakeCaseNamingStrategy | NamingStrategy | Convert from camelCase to Snake_case |
| SnakeToCamelCaseNamingStrategy | NamingStrategy | Convert from Snake_case to camelCase |