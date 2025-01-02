```java

@JdbcMapping(from = "conditionOne", to = "name", type = Types.VARCHAR)
@JdbcMapping(from = "conditionTwo", to = "gen", type = Types.VARCHAR)
@JdbcQuery(table = "employee", where = "first_name = :name and gender = :gen")
Employee getOneEmployeeWithConditionMapping(String conditionOne, String conditionTwo);
```

| ATTRIBUTE | TYPE   | REQUIRED | DEFAULT VALUE | DESCRIPTION                                                                     |
|-----------|--------|----------|---------------|---------------------------------------------------------------------------------|
| from      | String | YES      |               | Parameter name origin                                                           |
| to        | String | YES      |               | Destination parameter name                                                      |
| type      | int    | YES      |               | Parameter type, use the type according to the database. example: java.sql.Types |
