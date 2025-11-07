### DSL replaces static values ​​within simple annotations

### Example 1:

#### Repository without DSL
```java
@JdbcRepository
public interface PostgresPaginationRepository {   
    @JdbcPagination(table = "employee")
    JdbcPage<Employee> paginationEmployeesWithoutParameter();
}
```

#### Repository with DSL
```java
@JdbcRepository
public interface PostgresPaginationDslRepository {  
    @JdbcPagination.DSL
    JdbcPage<Employee> paginationEmployeesWithoutParameter();
}
```

#### Properties for DSL
```yml
spring:
  jdbc:
    repository:
      dsl:
        PostgresPaginationDslRepository:
          paginationEmployeesWithoutParameter:
            pagination: employee
```

---

### Example 2:

#### Repository without DSL
```java
@JdbcRepository
public interface PostgresQueryRepository {   
   
    @JdbcMapping(from = "employee.id", to = "employee_id", type = Types.BIGINT)
    @JdbcMapping(from = "department.id", to = "department_id", type = Types.VARCHAR)
    @JdbcJoinTable(table = "employee", alias = "e", on = "e.id = de.employee_id", join = JdbcJoinTable.Join.INNER)
    @JdbcQuery(table = "department_employee", alias = "de", where = "e.id = :employee_id and de.department_id = :department_id")
    Employee getOneEmployeeWithObjectCondition(DepartmentEmployee departmentEmployee);
}
```

#### Repository with DSL
```java
@JdbcRepository
public interface PostgresQueryDslRepository {  
    
    @JdbcQuery.DSL
    Employee getOneEmployeeWithObjectCondition(DepartmentEmployee departmentEmployee);
}
```

#### Properties for DSL
```yml
spring:
  jdbc:
    repository:
      dsl:
        PostgresQueryDslRepository:
          getOneEmployeeWithObjectCondition:
            query:
              table: department_employee
              alias: de
              where: e.id = :employee_id and de.department_id = :department_id
              join-tables:
                - table: employee
                  alias: e
                  'on': e.id = de.employee_id
                  join: inner
              mappings:
                - from: employee.id
                  to: employee_id
                  type: BIGINT
                - from: department.id
                  to: department_id
                  type: VARCHAR
```