```java
@JdbcRepository
public interface EmployeeRawPaginationRepository {
  
    @JdbcRawPagination(value = "select * from sch_test.employee")
    JdbcPage<Employee> paginationEmployeesWithoutParameter();
    
    @JdbcRawPagination(value = "select * from sch_test.employee where id = :id")
    JdbcPage<Employee> paginationEmployeesWithCondition(Integer id);
    
    @JdbcRawPagination(value = "select * from sch_test.employee where id between :from and :to")
    JdbcPage<Employee> paginationEmployeesWithConditionAndPageRequest(Integer from, Integer to, JdbcPageRequest pageRequest);
    
    @JdbcRawCountQuery("select (:max - 50)")
    @JdbcRawPagination(value = "select * from sch_test.employee where id <= :max")
    JdbcPage<EmployeeProjection> paginationEmployeeProyectionWithConditionAndPageRequestAndCountQuery(Integer max, JdbcPageRequest pageRequest);
}
```

###### _It only supports return value of type: JdbcPage_ ######

| ATTRIBUTE | TYPE                           | REQUIRED | DEFAULT VALUE       | DESCRIPTION                                                                                                         |
|-----------|--------------------------------|----------|---------------------|---------------------------------------------------------------------------------------------------------------------|
| value     | String                         | YES      |                     | Native Sql query                                                                                                    |                                                       
| mapper    | Class<? extends JdbcRowMapper> | NOT      | JdbcRowMapper.class | Class that extends Jdbc RowMapper, the class can be a bean, otherwise it will be created by its default constructor |
| loggeable | Boolean                        | NOT      | FALSE               | Print information about the method and its result to the console, at the method level                               |

#### Parameter type: JdbcPageRequest is optional ####
| STATIC METHOD                                    | DESCRIPTION                                                                         |
|--------------------------------------------------|-------------------------------------------------------------------------------------|
| JdbcPageRequest.ofPage(int page, int size)       | Set current page and number of results, example JdbcPageRequest.ofPage(1, 10)       |
| JdbcPageRequest.ofBounds(long offset, int limit) | Set query bounds, offset and total bound, example JdbcPageRequest.ofBounds(10, 100) |

#### Supported databases
- PostgresSQL
- SQLServer
- Oracle
- MySQL
- Informix