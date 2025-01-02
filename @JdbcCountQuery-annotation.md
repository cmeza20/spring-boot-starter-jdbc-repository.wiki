```java

@JdbcCountQuery(table = "employee", columns = "count(1)", where = "id <= :max")
@JdbcPagination(table = "employee", where = "id <= :max")
JdbcPage<EmployeeProjection> paginationEmployeeCountQuery(Integer max, JdbcPageRequest pageRequest);
```

###### _Can only be used in conjunction with @JdbcPagination or @JdbcRawPagination_ ######

| ATTRIBUTE             | TYPE                 | REQUIRED | DEFAULT VALUE            | DESCRIPTION                                                                     |
|-----------------------|----------------------|----------|--------------------------|---------------------------------------------------------------------------------|
| catalog               | String               | NOT      | ""                       | Catalog where the table is located                                              |                                                       |
| schema                | String               | NOT      | ""                       | Schema where the table is located                                               |                                                      
| columns               | String[]             | NOT      | []                       | Query count columns                                                             |                                                 
| table                 | String               | YES      |                          | Table name                                                                      |
| alias                 | String               | NOT      | "t"                      | Alias table                                                                     |
| where                 | String               | NOT      | ""                       | Condition of query                                                              |
| groupBy               | String[]             | NOT      | []                       | Query grouping                                                                  |
| columnsNamingStrategy | NamingStrategy.class | NOT      | NoOpNamingStrategy.class | Strategy to convert parameter/column names, overwrites the global configuration |
