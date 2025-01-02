```java
@JdbcRepository
public interface EmployeePaginationRepository {
    //Pagination
    //------------------------------------------------------
    @JdbcPagination(table = "employee")
    JdbcPage<Employee> paginationEmployeesWithoutParameter();

    @JdbcPagination(table = "employee", where = "id = :id")
    JdbcPage<Employee> paginationEmployeesWithCondition(Integer id);

    @JdbcPagination(table = "employee", where = "t.id between :from and :to", alias = "t")
    JdbcPage<Employee> paginationEmployeesWithConditionAndPageRequest(Integer from, Integer to, JdbcPageRequest pageRequest);

    @Override
    @JdbcMapping(from = "max", to = "max_c", type = Types.INTEGER)
    @JdbcCountQuery(table = "employee", columns = "(:max_c - 50)", where = "id = 1")
    @JdbcPagination(table = "employee", where = "id <= :max_c")
    JdbcPage<EmployeeProjection> paginationEmployeeProyectionWithConditionAndPageRequestAndCountQuery(@JdbcParam("max") Integer max, JdbcPageRequest pageRequest);
}
```

###### _It only supports return value of type: JdbcPage_ ######

| ATTRIBUTE             | TYPE                           | REQUIRED | DEFAULT VALUE            | DESCRIPTION                                                                                                         |
|-----------------------|--------------------------------|----------|--------------------------|---------------------------------------------------------------------------------------------------------------------|
| catalog               | String                         | NOT      | ""                       | Catalog where the table is located                                                                                  |                                                       |
| schema                | String                         | NOT      | ""                       | Schema where the table is located                                                                                   |                                                      
| columns               | String[]                       | NOT      | ["*"]                    | Query columns                                                                                                       |                                                 
| table                 | String                         | YES      |                          | Table name                                                                                                          |
| alias                 | String                         | NOT      | "t"                      | Alias table                                                                                                         |
| where                 | String                         | NOT      | ""                       | Condition of query                                                                                                  |
| orderBy               | String[]                       | NOT      | []                       | Query ordering                                                                                                      |
| groupBy               | String[]                       | NOT      | []                       | Query grouping                                                                                                      |                                                                                                    
| mapper                | Class<? extends JdbcRowMapper> | NOT      | JdbcRowMapper.class      | Class that extends Jdbc RowMapper, the class can be a bean, otherwise it will be created by its default constructor |
| loggeable             | Boolean                        | NOT      | FALSE                    | Print information about the method and its result to the console, at the method level                               |
| columnsNamingStrategy | NamingStrategy.class           | NOT      | NoOpNamingStrategy.class | Strategy to convert parameter/column names, overwrites the global configuration                                     |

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