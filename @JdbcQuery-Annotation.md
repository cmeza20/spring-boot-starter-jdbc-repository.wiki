```java

@JdbcRepository
public interface EmployeeQueryRepository {
    //Query
    //------------------------------------------------------
    @JdbcQuery(table = "employee")
    List<Employee> getAllEmployeeHarcoded();

    @JdbcQuery(table = "employee", where = "id = :idParam")
    Optional<Employee> getEmployeeOptionalWithConditionParam(@JdbcParam("idParam") Integer anotherId);

    @JdbcMapping(from = "conditionOne", to = "name", type = Types.VARCHAR)
    @JdbcMapping(from = "conditionTwo", to = "gen", type = Types.VARCHAR)
    @JdbcQuery(table = "employee", where = "first_name = :name and gender = :gen")
    Employee getOneEmployeeWithConditionMapping(String conditionOne, String conditionTwo);

    @JdbcQuery(table = "employee", alias = "e", columns = {"e.id", "e.first_name", "e.last_name"}, where = "e.id = :id")
    EmployeeProjection getOneEmployeeWithConditionWithProjection(Integer id);
}
```

###### _Supports return values of type: LIST, SET, MAP, STREAM, OPTIONAL, ARRAY and non-generic custom objects_ ######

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
