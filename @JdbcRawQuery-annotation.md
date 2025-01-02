```java
@JdbcRepository
public interface EmployeeRawQueryRepository {
    //Raw Query
    //------------------------------------------------------

    @JdbcRawQuery(value = "${properties.employee.query.all}")
    Set<Employee> getAllEmployeeSetFromProperties();

    @JdbcRawQuery(value = "file:/jdbc-employee.sql")
    Stream<Employee> getAllEmployeeStreamFromFile();

    @JdbcRawQuery(value = "select * from sch_test.employee where id = :idParam")
    Employee getOneEmployeeWithConditionParam(@JdbcParam("idParam") Integer anotherId);

    @JdbcMapping(from = "employee.id", to = "employee_id", type = Types.BIGINT)
    @JdbcMapping(from = "department.id", to = "department_id", type = Types.VARCHAR)
    @JdbcRawQuery(value = "select e.* from sch_test.department_employee de " +
            "inner join sch_test.employee e on e.id = de.employee_id " +
            "where e.id = :employee_id and de.department_id = :department_id")
    Employee getOneEmployeeWithObjectCondition(DepartmentEmployee departmentEmployee);
}
```

###### _Supports return values of type: LIST, SET, MAP, STREAM, OPTIONAL, ARRAY and non-generic custom objects_ ######



| ATTRIBUTE | TYPE                           | REQUIRED | DEFAULT VALUE       | DESCRIPTION                                                                                                         |
|-----------|--------------------------------|----------|---------------------|---------------------------------------------------------------------------------------------------------------------|
| value     | String                         | YES      |                     | Native Sql query                                                                                                    |                                                       
| mapper    | Class<? extends JdbcRowMapper> | NOT      | JdbcRowMapper.class | Class that extends Jdbc RowMapper, the class can be a bean, otherwise it will be created by its default constructor |
| loggeable | Boolean                        | NOT      | FALSE               | Print information about the method and its result to the console, at the method level                               |