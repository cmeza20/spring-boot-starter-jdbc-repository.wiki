```java

@JdbcRepository
public interface ExecuteRepository {

    @Override
    @JdbcExecute("delete from sch_test.department where id = :id")
    int deleteDepartmentWithReturningInt(@JdbcParam("id") String id);

    @Override
    @JdbcExecute("delete from sch_test.employee where id = :id")
    int deleteEmployeeWithReturningInt(Integer id);

    @Override
    @JdbcExecute("delete from sch_test.employee where first_name in (:names)")
    int deleteEmployeesWithArrayAndReturningInt(String... names);

    @Override
    @JdbcMapping(from = "id", to = "var_id", type = Types.VARCHAR)
    @JdbcMapping(from = "deptName", to = "var_dept_name", type = Types.VARCHAR)
    @JdbcExecute("call sch_test.sp_department_create(:var_id, :var_dept_name)")
    void executeCallDepartmentCreateWithoutResult(Department department);
}
```

###### _Supports return values of type: INT, INT[] and VOID_ ######

| ATTRIBUTE | TYPE    | REQUIRED | DEFAULT VALUE | DESCRIPTION                                                                           |
|-----------|---------|----------|---------------|---------------------------------------------------------------------------------------|
| value     | String  | YES      |               | Native plsql                                                                          |
| loggeable | Boolean | NOT      | FALSE         | Print information about the method and its result to the console, at the method level |
