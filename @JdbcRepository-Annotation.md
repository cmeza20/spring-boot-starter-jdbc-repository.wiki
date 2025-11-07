```java
@JdbcRepository
public interface UserRepository {
    // Methods
}
```

| ATTRIBUTE                  | TYPE    | REQUIRED | DEFAULT VALUE          | DESCRIPTION                                                      |
|----------------------------|---------|----------|------------------------|------------------------------------------------------------------|
| loggable                  | Boolean | NOT      | FALSE                  | Print information about the method and its result to the console |
| catalog                    | String  | NOT      | ""                     | Sets the catalog to the repository level                         |
| schema                     | String  | NOT      | ""                     | Sets the schema to the repository level                          |
| repositoryTemplateBeanName | String  | NOT      | jdbcRepositoryTemplate | Bean name JdbcRepositoryTemplate                                 |
| dslName | String | NOT | "" | DSL name that replaces the class name |