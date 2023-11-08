```java
@JdbcRepository
public interface UserRepository {
    
  //Through parameters  
  @JdbcInsert(table = "user", columns = {"name", "lastname"}, generatedKeyColumns = "id")
  int userInsert(String name, String lastname);

  //Via custom object
  @JdbcInsert(table = "user", columns = {"name", "lastname"}, generatedKeyColumns = "id")
  int userInsert2(User user);

  //Through custom object, returns an object of Number type
  @JdbcInsert(table = "user", columns = {"name", "lastname"}, generatedKeyColumns = "id")
  Number userInsert3(User user);

  //Using a list of custom objects, returns an array of ids
  @JdbcInsert(table = "user", columns = {"name", "lastname"}, generatedKeyColumns = "id")
  int[] userInsert4(List<User> users);

  //Using a custom object and returns a Keyholder with the specified generatedKeyColumns
  @JdbcInsert(table = "user", columns = {"name", "lastname"}, generatedKeyColumns = "id")
  KeyHolder userInsert5(User user);
  
  //Insert with NamingStrategy
  @JdbcInsert(table = "user", columns = {"userName", "lastName"}, generatedKeyColumns = "userId", columnsNamingStrategy = CamelToSnakeCaseNamingStrategy.class)
  KeyHolder userInsert6(User user);
}
```

###### _Supports return values of type: INT, INT[] INTEGER, INTEGER[], NUMBER, KEYHOLDER AND ARRAY_ ######

| ATTRIBUTE                      | TYPE     | REQUIRED | DEFAULT VALUE | DESCRIPTION                                                                                |
|--------------------------------|----------|----------|---------------|--------------------------------------------------------------------------------------------|
| table                          | String   | YES      |               | Table name                                                                                 |
| catalog                        | String   | NOT      | ""            | Catalog where the table is located                                                         |
| schema                         | String   | NOT      | ""            | Schema where the table is located                                                          |
| columns                        | String[] | NOT      | []            | Columns that are indicated in the "insert into()"                                          |
| generatedKeyColumns            | String[] | NOT      | []            | Name of columns (IDs) that will be returned after execution                                |
| accessTableColumnMetaData      | Boolean  | NOT      | TRUE          | Specify whether the parameter meta-data for the call should be used. The default is true   |
| overrideIncludeSynonymsDefault | Boolean  | NOT      | FALSE         | Specify whether the default for including synonyms should be changed. The default is false |
| loggeable                      | Boolean  | NOT      | FALSE         | Print information about the method and its result to the console, at the method level      |
| columnsNamingStrategy| NamingStrategy.class| NOT      | NoOpNamingStrategy.class | Strategy to convert parameter/column names, overwrites the global configuration         |

###### _columnsNamingStrategy definition_ ######

| CLASS      | TYPE     |  DESCRIPTION  |
| -----------|----------|---------------|
| NoOpNamingStrategy | NamingStrategy | Without operation |
| CamelToSnakeCaseNamingStrategy| NamingStrategy | Convert from camelCase to Snake_case |
| SnakeToCamelCaseNamingStrategy| NamingStrategy | Convert from Snake_case to camelCase |