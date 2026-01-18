```java

@JdbcParamFilter({"employee.id", "department.id"})   
@JdbcQuery(table = "department_employee", alias = "de", where = "e.id = :employee_id and de.department_id = :department_id")
Employee getOneEmployeeWithObjectConditionAndClassAttribute(DepartmentEmployee departmentEmployee);
```

| ATTRIBUTE | TYPE   | REQUIRED | DEFAULT VALUE       | DESCRIPTION                        |
|-----------|--------|----------|---------------------|------------------------------------|
| value   | String[] | YES      |                   | List of attributes that will be taken into account as parameters |
