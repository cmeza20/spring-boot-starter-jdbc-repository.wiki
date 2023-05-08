```java
public interface JdbcRepositoryOperations {
    JdbcQueryBuilder query(String sql);

    JdbcPaginationBuilder pagination(String sql);

    JdbcUpdateBuilder update(String sql);

    JdbcBatchUpdateBuilder batchUpdate(String sql);

    JdbcInsertBuilder insert(String tableName);

    JdbcRoutineBuilder function(String functionName);

    JdbcRoutineBuilder procedure(String procedureName);
}
```


#### JdbcRepositoryTemplate custom methods
| METHOD                          | DESCRIPTION                       |
|---------------------------------|-----------------------------------|
| query(String sql)               | Initialize JdbcQueryBuilder       |
| pagination(String sql)          | Initialize JdbcPaginationBuilder  |
| update(String sql)              | Initialize JdbcUpdateBuilder      |
| batchUpdate(String sql)         | Initialize JdbcBatchUpdateBuilder |
| insert(String tableName)        | Initialize JdbcInsertBuilder      |
| function(String functionName)   | Initialize JdbcRoutineBuilder     |
| procedure(String procedureName) | Initialize JdbcRoutineBuilder     |


#### JdbcBuilder (Parent builder)
| METHOD                                                                   | DESCRIPTION                                                                     |
|--------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| withParameter(String parameterName, Object parameterValue)               | Add individual parameter                                                        |
| withParameter(String parameterName, Object parameterValue, int sqlType); | Add individual parameter indicating its type                                    |
| withParameter(Object object)                                             | Add individual parameter of type object, could be a list, set, array, map, etc. |
| withParameterList(List<?> objects)                                       | Add List type parameters                                                        |
| withParameterMap(Map<?, ?> objects)                                      | Add Map type parameters                                                         |
| withParameterSet(Set<?> objects)                                         | Add Set type parameters                                                         |
| withRowMapper(RowMapper<?> rowMapper)                                    | Add a Rowmapper                                                                 |
| loggeable(boolean loggeable)                                             | Displays information about the query/execution in the console                   |

#### JdbcQueryBuilder
| METHOD                                         | DESCRIPTION                                               |
|------------------------------------------------|-----------------------------------------------------------|
| R fetchOne                                     | Returns an object                                         |
| R fetchOne(Class<R> resultType)                | Returns an object from the parameter "Class<R>"           |
| Optional<R> fetchOptional()                    | Returns an optional object                                |
| Optional<R> fetchOptional(Class<R> resultType) | Returns an optional object from the parameter "Class<R>"  |
| List<R> fetchList()                            | Returns a List of objects                                 |
| List<R> fetchList(Class<R> resultType)         | Returns a List of objects from the parameter "Class<R>"   |
| Set<R> fetchSet()                              | Returns a Set of objects                                  |
| Set<R> fetchSet(Class<R> resultType)           | Returns a Set of objects from the parameter "Class<R>"    |
| Stream<R> fetchStream()                        | Returns a Stream of objects                               |
| Stream<R> fetchStream(Class<R> resultType)     | Returns a Stream of objects from the parameter "Class<R>" |
| R[] fetchArray(Class<R> resultType)            | Returns a Array of objects from the parameter "Class<R>"  |
| Map<String, Object> fetchMap()                 | Returns a Map of objects                                  |


#### JdbcPaginationBuilder
| METHOD                                                                  | DESCRIPTION                                                                                  |
|-------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| withPageRequest(JdbcPageRequest pageRequest)                            | Sets an object of the JdbcPageRequest class as a parameter                                   |
| withCountQuery(String customCountquery)                                 | Sets the custom count query                                                                  |
| JdbcPage<R> fetchPage()                                                 | Returns a "JdbcPage"                                                                         |
| JdbcPage<R> fetchPage(Class<R> resultType)                              | Returns a "JdbcPage" from the parameter "Class<R>"                                           |
| JdbcPage<R> fetchPage(JdbcPageRequest pageRequest)                      | Returns a "JdbcPage" by setting the JdbcPageRequest parameter                                |
| JdbcPage<R> fetchPage(JdbcPageRequest pageRequest, Class<R> resultType) | Returns a "JdbcPage" by setting the JdbcPageRequest parameter, from the parameter "Class<R>" |


#### JdbcUpdateBuilder
| METHOD                                       | DESCRIPTION                                                             |
|----------------------------------------------|-------------------------------------------------------------------------|
| withKeyColumnNames(String... keyColumnNames) | Sets the keys that will be returned                                     |
| int execute()                                | Executes the query returning the number of records affected             |
| KeyHolder executeWithKey()                   | Executes the query returning the indicated keys in "withKeyColumnNames" |

#### JdbcBatchUpdateBuilder
| METHOD          | DESCRIPTION                                                     |
|-----------------|-----------------------------------------------------------------|
| int[] execute() | Executes the batch query returning an array of affected records |


#### JdbcInsertBuilder
| METHOD                                                 | DESCRIPTION                                                                                |
|--------------------------------------------------------|--------------------------------------------------------------------------------------------|
| withSchema(String schema)                              | Sets the schema of the table                                                               |
| withCatalog(String catalog)                            | Sets the catalog of the table                                                              |
| withColumns(String... columns)                         | Sets the columns of the table                                                              |
| withGeneratedKeyColumns(String... generatedKeyColumns) | Sets the table keys                                                                        |
| withAccessTableColumnMetaData(boolean value)           | Specify whether the parameter meta-data for the call should be used. The default is true   |
| withOverrideIncludeSynonymsDefault(boolean value)      | Specify whether the default for including synonyms should be changed. The default is false |
| int execute()                                          | Executes the insert and returns the number of records affected                             |
| int[] executeBatch()                                   | Execute the batch insert and return an array with the number of records affected           |
| KeyHolder executeAndReturnKeyHolder()                  | execute the insert and return the keys set in "withGeneratedKeyColumns"                    |


#### JdbcRoutineBuilder
| METHOD                                              | DESCRIPTION                                                                               |
|-----------------------------------------------------|-------------------------------------------------------------------------------------------|
| withSchema(String schema)                           | Sets the schema of the table                                                              |
| withCatalog(String catalog)                         | Sets the catalog of the table                                                             |
| withInParameterNames(String... inParameterNames)    | Not used yet                                                                              |
| withOutParameters(SqlOutParameter... outParameters) | Sets the return values                                                                    |
| withOutParameter(String parameter, int sqlType)     | Sets the return value                                                                     |
| withAccessCallParameterMetaData(boolean value)      | Specify whether the parameter meta-data for the call should be used. The default is true. |
| T execute()                                         | Executes and returns the object defined in the RowMapper                                  |
| T execute(Class<T> returnType)                      | Executes and returns the object defined in the parameter "Class<T>"                       |
| List<T> executeList()                               | Executes and returns a List of objects defined in the RowMapper                           |
| List<T> executeList(Class<T> returnType)            | Executes and returns a List of objects defined in the parameter "Class<T>"                |
| Set<T> executeSet()                                 | Executes and returns a Set of objects defined in the RowMapper                            |
| Set<T> executeSet(Class<T> returnType)              | Executes and returns a Set of objects defined in the parameter "Class<T>"                 |
| Stream<T> executeStream()                           | Executes and returns a Stream of objects defined in the RowMapper                         |
| Stream<T> executeStream(Class<T> returnType)        | Executes and returns a Stream of objects defined in the parameter "Class<T>"              |
| Optional<T> executeOptional()                       | Executes and returns a Optional of object defined in the RowMapper                        |
| Optional<T> executeOptional(Class<T> returnType)    | Executes and returns a Optional of object defined in the parameter "Class<T>"             |
| T[] executeArray(Class<T> returnType)               | Executes and returns a Array of objects defined in the parameter "Class<T>"               |
| Map<String, Object> executeMap()                    | Executes and returns a Map of objects                                                     |

### Example

#### Interface
```java
public interface UserManualRepository {
    User queryOne(Long id);

    JdbcPage<User> paginationAll(JdbcPageRequest pageRequest);

    int update(Long id);

    int[] insertBatch(List<User> temps);

    Number simpleInsert(User user);

    Optional<User> functionUser(Long id);

    Date procedureCreatedAt(Long id);
}
```

#### Implementation
```java
@Repository
public class UserManualRepositoryImpl implements UserManualRepository {

    @Autowired
//    @Qualifier("sqlServerRepositoryTemplate")
//    @Qualifier("mysqlRepositoryTemplate")
    private JdbcRepositoryTemplate jdbcRepositoryTemplate;

    @Autowired
    private JdbcPropertyResolver jdbcPropertyResolver;

    @Override
    public User queryOne(Long id) {
        return jdbcRepositoryTemplate
                .query("select * from user where id = :id")
                .withParameter("id", id, Types.INTEGER)
                .fetchOne(User.class);
    }

    @Override
    public JdbcPage<User> paginationAll(JdbcPageRequest pageRequest) {
        return jdbcRepositoryTemplate
                .pagination("select * from user")
                .withPageRequest(pageRequest)
                .fetchPage(User.class);
    }

    @Override
    public int update(String name, Long id) {
        return jdbcRepositoryTemplate
                .update("update user set name = :name where id = :id")
                .withParameter("name", name, Types.VARCHAR)
                .withParameter("id", id, Types.INTEGER)
                .execute();
    }

    @Override
    public int[] insertBatch(List<User> temps) {
        return jdbcRepositoryTemplate
                .batchUpdate("insert into user(name, lastname) values (:name, :lastname)")
                .withParameterList(temps)
                .execute();
    }

    @Override
    public Number simpleInsert(User user) {
        return jdbcRepositoryTemplate
                .insert("user")
                .withColumns("name", "lastname")
                .withGeneratedKeyColumns("id")
                .withParameter(user)
                .execute();
    }

    @Override
    public Optional<User> functionUser(Long id) {
        return jdbcRepositoryTemplate
                .function("fn_users_get_one")
                .withParameter("var_id", id, Types.INTEGER)
                .executeOptional(User.class);
    }

    @Override
    public Date procedureCreatedAt(Long id) {
        return jdbcRepositoryTemplate
                .procedure("sp_users_created_at")
                .withParameter("var_id", id, Types.INTEGER)
                .withOutParameter("created_at", Types.TIMESTAMP)
                .execute(Date.class);
    }

    @Override
    public int userUpdateWithPlaceholder(String name, Long id) {
        return jdbcRepositoryTemplate
                .update(jdbcPropertyResolver.resolveRequiredPlaceholders("file:/update_with_placeholder.sql"))
                .withParameter("name", name, Types.VARCHAR)
                .withParameter("id", id, Types.INTEGER)
                .execute();
    }


}
```

### With JdbcRepositoryDaoSupport
JdbcRepositoryDaoSupport implements JdbcRepositoryAware, and has the reserved attributes of:
- template = JdbcRepositoryTemplate instance
- resolver = JdbcPropertyResolver instance

#### Example
```java
@Repository
public class UserManualRepositoryWithDaoSeupporImpl extends JdbcRepositoryDaoSupport implements UserManualRepository {

    @Override
    protected String getQualifier() {
//        return "sqlServerRepositoryTemplate";
//        return "mysqlRepositoryTemplate";
        return null;
    }

    @Override
    public User queryOne(Long id) {
        return template
                .query("select * from user where id = :id")
                .withParameter("id", id, Types.INTEGER)
                .fetchOne(User.class);
    }

    @Override
    public JdbcPage<User> paginationAll(JdbcPageRequest pageRequest) {
        return template
                .pagination("select * from user")
                .withPageRequest(pageRequest)
                .fetchPage(User.class);
    }

    @Override
    public int update(String name, Long id) {
        return template
                .update("update user set name = :name where id = :id")
                .withParameter("name", name, Types.VARCHAR)
                .withParameter("id", id, Types.INTEGER)
                .execute();
    }

    @Override
    public int[] insertBatch(List<User> temps) {
        return template
                .batchUpdate("insert into user(name, lastname) values (:name, :lastname)")
                .withParameterList(temps)
                .execute();
    }

    @Override
    public Number simpleInsert(User user) {
        return template
                .insert("user")
                .withColumns("name", "lastname")
                .withGeneratedKeyColumns("id")
                .withParameter(user)
                .execute();
    }

    @Override
    public Optional<User> functionUser(Long id) {
        return template
                .function("fn_users_get_one")
                .withParameter("var_id", id, Types.INTEGER)
                .executeOptional(User.class);
    }

    @Override
    public Date procedureCreatedAt(Long id) {
        return template
                .procedure("sp_users_created_at")
                .withParameter("var_id", id, Types.INTEGER)
                .withOutParameter("created_at", Types.TIMESTAMP)
                .execute(Date.class);
    }

    @Override
    public int userUpdateWithPlaceholder(String name, Long id) {
        return template
                .update(resolver.resolveRequiredPlaceholders("file:/update_with_placeholder.sql"))
                .withParameter("name", name, Types.VARCHAR)
                .withParameter("id", id, Types.INTEGER)
                .execute();
    }


}
```