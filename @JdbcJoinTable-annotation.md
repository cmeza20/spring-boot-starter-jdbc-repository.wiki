```java

@JdbcJoinTable(table = "salary", alias = "s", on = "s.employee_id = e.id", join = JdbcJoinTable.Join.INNER)
@JdbcQuery(table = "employee", alias = "e", where = "e.id = :id")
EmployeeAndSalaryProjection getEmployeeJoinTable(Integer id);
```

| ATTRIBUTE | TYPE   | REQUIRED | DEFAULT VALUE       | DESCRIPTION                        |
|-----------|--------|----------|---------------------|------------------------------------|
| catalog   | String | NOT      | ""                  | Catalog where the table is located |                                                       |
| schema    | String | NOT      | ""                  | Schema where the table is located  |
| table     | String | YES      |                     | Table name                         |
| alias     | String | YES      |                     | Alias table                        |                                                     |
| on        | String | YES      |                     | Condition to join both tables      |                                                     |
| join      | String | NOT      | Join.INNER          | Join type                          |                                                     |
| position  | String | NOT      | JoinPosition.NORMAL | Join position                      |                                                     |

###### _Join_ ######

| VALUE      |
|------------|
| Join.INNER |
| Join.LEFT  |
| Join.RIGHT |
| Join.FULL  |

###### _Position_ ######

| VALUE               |
|---------------------|
| JoinPosition.NORMAL |
| JoinPosition.START  |
