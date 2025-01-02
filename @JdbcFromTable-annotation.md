```java

@JdbcFromTable(table = "employee", alias = "e")
@JdbcUpdate(table = "department_employee", alias = "de",
        updateSets = {"department_id = :departmentId"},
        where = "de.employee_id = e.id and e.first_name = :firstName and e.last_name = :lastName",
        keyColumnNames = {"department_id", "employee_id"})
KeyHolder updateAndReturningHolder(String firstName, String lastName, String departmentId);
```

| ATTRIBUTE | TYPE   | REQUIRED | DEFAULT VALUE | DESCRIPTION                        |
|-----------|--------|----------|---------------|------------------------------------|
| catalog   | String | NOT      | ""            | Catalog where the table is located |                                                       |
| schema    | String | NOT      | ""            | Schema where the table is located  |
| table     | String | YES      |               | Table name                         |
| alias     | String | YES      |               | Alias table                        |                                                     |
