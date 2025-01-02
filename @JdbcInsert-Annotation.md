```java

@JdbcRepository
public interface EmployeeInsertRepository {

    @JdbcInsert(table = "department", columns = {"id", "dept_name"})
    int insertDepartmentWithReturnInt(String id, String deptName);

    @JdbcMapping(from = "anotherId", to = "id", type = Types.VARCHAR)
    @JdbcMapping(from = "anotherDeptName", to = "deptName", type = Types.VARCHAR)
    @JdbcInsert(table = "department", columns = {"id", "dept_name"})
    Integer insertDepartmentWithParamAndReturnInteger(String anotherId, String anotherDeptName);

    @JdbcInsert(table = "employee", columns = {"first_name", "last_name", "gender", "birth_date", "hire_date"}, generatedKeyColumns = "id")
    KeyHolder insertEmployeeWithModelAndReturnKeyHolder(Employee employee);

    @JdbcInsert(table = "employee", columns = {"first_name", "last_name", "gender", "birth_date", "hire_date"})
    int[] insertEmployeeBatchListAndReturnArray(List<Employee> employees);

    @JdbcInsert(table = "employee", columns = {"first_name", "last_name", "gender", "birth_date", "hire_date"})
    int[] insertEmployeeBatchSetAndReturnArray(Set<Employee> employees);

    @JdbcInsert(table = "employee", columns = {"first_name", "last_name", "gender", "birth_date", "hire_date"})
    int[] insertEmployeeBatchArrayAndReturnArray(Employee[] employees);

    @JdbcMapping(from = "another_first_name", to = "first_name", type = Types.VARCHAR)
    @JdbcMapping(from = "another_gender", to = "gender", type = Types.VARCHAR)
    @JdbcInsert(table = "employee", columns = {"first_name", "last_name", "gender", "birth_date", "hire_date"})
    int[] insertEmployeeBatchMapAndReturnArray(Map<String, Object> map);
}
```

###### _Supports return values of type: INT, INT[] INTEGER, INTEGER[], NUMBER, KEYHOLDER AND ARRAY_ ######

| ATTRIBUTE                      | TYPE                 | REQUIRED | DEFAULT VALUE            | DESCRIPTION                                                                                |
|--------------------------------|----------------------|----------|--------------------------|--------------------------------------------------------------------------------------------|
| table                          | String               | YES      |                          | Table name                                                                                 |
| catalog                        | String               | NOT      | ""                       | Catalog where the table is located                                                         |
| schema                         | String               | NOT      | ""                       | Schema where the table is located                                                          |
| columns                        | String[]             | NOT      | []                       | Columns that are indicated in the "insert into()"                                          |
| generatedKeyColumns            | String[]             | NOT      | []                       | Name of columns (IDs) that will be returned after execution                                |
| accessTableColumnMetaData      | Boolean              | NOT      | TRUE                     | Specify whether the parameter meta-data for the call should be used. The default is true   |
| overrideIncludeSynonymsDefault | Boolean              | NOT      | FALSE                    | Specify whether the default for including synonyms should be changed. The default is false |
| loggeable                      | Boolean              | NOT      | FALSE                    | Print information about the method and its result to the console, at the method level      |
| columnsNamingStrategy          | NamingStrategy.class | NOT      | NoOpNamingStrategy.class | Strategy to convert parameter/column names, overwrites the global configuration            |

###### _columnsNamingStrategy definition_ ######

| CLASS                          | TYPE           | DESCRIPTION                          |
|--------------------------------|----------------|--------------------------------------|
| NoOpNamingStrategy             | NamingStrategy | Without operation                    |
| CamelToSnakeCaseNamingStrategy | NamingStrategy | Convert from camelCase to Snake_case |
| SnakeToCamelCaseNamingStrategy | NamingStrategy | Convert from Snake_case to camelCase |