#### JdbcRepositoryOperations

```java
public interface JdbcRepositoryOperations {
    JdbcQueryBuilder query(String query);

    JdbcQueryBuilder query(JdbcSelectFactory selectFactory);

    JdbcPaginationBuilder pagination(String sql);

    JdbcPaginationBuilder pagination(JdbcSelectFactory selectBuilder);

    JdbcUpdateBuilder update(String sql);

    JdbcUpdateBuilder update(JdbcUpdateFactory jdbcUpdateFactory);

    JdbcInsertBuilder insert(String tableName);

    JdbcRoutineBuilder function(String functionName);

    JdbcRoutineBuilder procedure(String procedureName);

    JdbcExecuteBuilder execute(String sql);

    JdbcCallBuilder call(String callName);

    JdbcGenericFactory factories();

    JdbcDatabaseMatadata getMetadata();

    String getRepositoryBeanName();
}
```

#### JdbcRepositoryTemplate methods

| METHOD                                      | DESCRIPTION                                     |
|---------------------------------------------|-------------------------------------------------|
| query(String sql)                           | Initialize JdbcQueryBuilder                     |
| query(JdbcSelectFactory selectFactory)      | Initialize JdbcQueryBuilder                     |
| pagination(String sql)                      | Initialize JdbcPaginationBuilder                |
| pagination(JdbcSelectFactory selectBuilder) | Initialize JdbcPaginationBuilder                |
| update(String sql)                          | Initialize JdbcUpdateBuilder                    |
| update(JdbcUpdateFactory jdbcUpdateFactory) | Initialize JdbcUpdateBuilder                    |
| insert(String tableName)                    | Initialize JdbcInsertBuilder                    |
| function(String functionName)               | Initialize JdbcRoutineBuilder                   |
| procedure(String procedureName)             | Initialize JdbcRoutineBuilder                   |
| execute(String sql)                         | Initialize JdbcExecuteBuilder                   |
| call(String callName)                       | Initialize JdbcCallBuilder                      |
| factories()                                 | Initialize JdbcGenericFactory (view next table) |
| getMetadata()                               | Initialize JdbcDatabaseMatadata                 |
| getRepositoryBeanName()                     | Get RepositoryBeanName                          |

#### JdbcGenericFactory

```java
public interface JdbcRepositoryOperations {
    JdbcSelectFactory select(String table);

    JdbcUpdateFactory update(String table, String... updateSets);
}
```

#### JdbcGenericFactory methods

| METHOD                                                | DESCRIPTION                  |
|-------------------------------------------------------|------------------------------|
| select(String table)                                  | Initialize JdbcSelectFactory |
| JdbcUpdateFactory(String table, String... updateSets) | Initialize JdbcUpdateFactory |

#### JdbcGenericBuilder (Parent builder)

| METHOD                                                                   | DESCRIPTION                                                                     |
|--------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| withParameter(String parameterName, Object parameterValue)               | Add individual parameter                                                        |
| withParameter(String parameterName, Object parameterValue, int sqlType); | Add individual parameter indicating its type                                    |
| withParameter(Object object)                                             | Add individual parameter of type object, could be a list, set, array, map, etc. |
| withParameterList(List<?> objects)                                       | Add List type parameters                                                        |
| withParameterMap(Map<?, ?> objects)                                      | Add Map type parameters                                                         |
| withParameterSet(Set<?> objects)                                         | Add Set type parameters                                                         |
| withRowMapper(RowMapper<?> rowMapper)                                    | Add a Rowmapper                                                                 |
| withRowMapper(Class<? extends RowMapper<?>> rowMapperClass)              | Add a Rowmapper class                                                           |
| withKey(String key)                                                      | Repository Name Identification                                                  |
| loggeable(boolean loggeable)                                             | Displays information about the query/execution in the console                   |
| withMapping(String to, int sqlType)                                      | Add mapping parameter to and type                                               |
| withMapping(String to, String from)                                      | Add mapping parameter to and from                                               |
| withMapping(String to, String from, int sqlType)                         | Add mapping parameter to, from and type                                         |
| withMapping(MappingDefinition mappingDefinition)                         | Add mapping parameter from definition                                           |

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
| withCountQuery(QueryDefinition queryDefinition)                         | Sets the custom count query from definition                                                  |
| JdbcPage<R> fetchPage()                                                 | Returns a "JdbcPage"                                                                         |
| JdbcPage<R> fetchPage(Class<R> resultType)                              | Returns a "JdbcPage" from the parameter "Class<R>"                                           |
| JdbcPage<R> fetchPage(JdbcPageRequest pageRequest)                      | Returns a "JdbcPage" by setting the JdbcPageRequest parameter                                |
| JdbcPage<R> fetchPage(JdbcPageRequest pageRequest, Class<R> resultType) | Returns a "JdbcPage" by setting the JdbcPageRequest parameter, from the parameter "Class<R>" |

#### JdbcUpdateBuilder

| METHOD                                       | DESCRIPTION                                                             |
|----------------------------------------------|-------------------------------------------------------------------------|
| int execute()                                | Executes the query returning the number of records affected             |
| KeyHolder executeWithKey()                   | Executes the query returning the indicated keys in "withKeyColumnNames" |
| withKeyColumnNames(String... keyColumnNames) | Sets the keys that will be returned                                     |

#### JdbcInsertBuilder

| METHOD                                                 | DESCRIPTION                                                                                |
|--------------------------------------------------------|--------------------------------------------------------------------------------------------|
| int execute()                                          | Executes the insert and returns the number of records affected                             |
| int[] executeBatch()                                   | Execute the batch insert and return an array with the number of records affected           |
| KeyHolder executeAndReturnKeyHolder()                  | execute the insert and return the keys set in "withGeneratedKeyColumns"                    |
| withSchema(String schema)                              | Sets the schema of the table                                                               |
| withCatalog(String catalog)                            | Sets the catalog of the table                                                              |
| withColumns(String... columns)                         | Sets the columns of the table                                                              |
| withGeneratedKeyColumns(String... generatedKeyColumns) | Sets the table keys                                                                        |
| withAccessTableColumnMetaData(boolean value)           | Specify whether the parameter meta-data for the call should be used. The default is true   |
| withOverrideIncludeSynonymsDefault(boolean value)      | Specify whether the default for including synonyms should be changed. The default is false |

#### JdbcRoutineBuilder

| METHOD                                                    | DESCRIPTION                                                                               |
|-----------------------------------------------------------|-------------------------------------------------------------------------------------------|
| T execute(Class<T> returnType)                            | Executes and returns the object defined in the parameter "Class<T>"                       |
| List<T> executeList()                                     | Executes and returns a List of objects defined in the RowMapper                           |
| List<T> executeList(Class<T> returnType)                  | Executes and returns a List of objects defined in the parameter "Class<T>"                |
| Set<T> executeSet()                                       | Executes and returns a Set of objects defined in the RowMapper                            |
| Set<T> executeSet(Class<T> returnType)                    | Executes and returns a Set of objects defined in the parameter "Class<T>"                 |
| Stream<T> executeStream()                                 | Executes and returns a Stream of objects defined in the RowMapper                         |
| Stream<T> executeStream(Class<T> returnType)              | Executes and returns a Stream of objects defined in the parameter "Class<T>"              |
| Optional<T> executeOptional()                             | Executes and returns a Optional of object defined in the RowMapper                        |
| Optional<T> executeOptional(Class<T> returnType)          | Executes and returns a Optional of object defined in the parameter "Class<T>"             |
| T[] executeArray(Class<T> returnType)                     | Executes and returns a Array of objects defined in the parameter "Class<T>"               |
| Map<String, Object> executeMap()                          | Executes and returns a Map of objects                                                     |
| withSchema(String schema)                                 | Sets the schema of the table                                                              |
| withCatalog(String catalog)                               | Sets the catalog of the table                                                             |
| withInParameterNames(String... inParameterNames)          | Not used yet                                                                              |
| withOutParameters(SqlOutParameter... outParameters)       | Sets the return values                                                                    |
| withOutParameter(String parameter, int sqlType)           | Sets the return value                                                                     |
| withRowMapperParameterName(String rowMapperParameterName) | Sets the rowMapper parameter name                                                         |
| withAccessCallParameterMetaData(boolean value)            | Specify whether the parameter meta-data for the call should be used. The default is true. |

#### JdbcExecuteBuilder

| METHOD               | DESCRIPTION                  |
|----------------------|------------------------------|
| int execute()        | Execute and return int       |
| int[] executeBatch() | Execute and return int array |

#### JdbcCallBuilder

| METHOD                               | DESCRIPTION                   |
|--------------------------------------|-------------------------------|
| int execute()                        | Call and return int           |
| withSchema(String schema)            | Sets the schema               |
| withCatalog(String catalog)          | Sets the catalog              |
| withParameters(String... parameters) | Sets the parameters array     |
| withType(JdbcCall.CallType type)     | Sets the call type: CALL/EXEC |

#### JdbcDatabaseMatadata

| METHOD                             | DESCRIPTION                     |
|------------------------------------|---------------------------------|
| String getDatabaseProductName()    | Return database product         |
| String getDatabaseProductVersion() | String database product version |

#### JdbcSelectFactory

| METHOD                                                                                                       | DESCRIPTION                                                                                  |
|--------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| withSchema(String schema)                                                                                    | Sets the schema of the table                                                                 |
| withCatalog(String catalog)                                                                                  | Sets the catalog of the table                                                                |
| withColumns(String... columns)                                                                               | Sets the columns of the table                                                                |
| withOrderBy(String... orderBy)                                                                               | Sets the orders of the table                                                                 |
| withGroupBy(String... groupBy)                                                                               | Sets the groups of the table                                                                 |
| withAlias(String alias)                                                                                      | Sets alias of the table                                                                      |
| withWhere(String where)                                                                                      | Sets condition of the query                                                                  |
| withJoinTable(JoinTableDefinition tableDefinition)                                                           | Sets Join table from definition                                                              |
| withJoinTable(JoinTableDefinition[] tableDefinitions)                                                        | Sets Join tables from definitions                                                            |
| withJoinTable(String table)                                                                                  | Generate and set Join table from table name                                                  |
| withJoinTable(String table, JdbcJoinTable.Join join)                                                         | Generate and set Join table from table name and join type                                    |
| withJoinTable(String table, String on, JdbcJoinTable.Join join)                                              | Generate and set Join table from table name, condition and join type                         |
| withJoinTable(String table, String alias, String on, JdbcJoinTable.Join join)                                | Generate and set Join table from table name, alias, condition and join type                  |
| withJoinTable(String schema, String table, String alias, String on, JdbcJoinTable.Join join)                 | Generate and set Join table from table schema, name, alias, condition and join type          |
| withJoinTable(String catalog, String schema, String table, String alias, String on, JdbcJoinTable.Join join) | Generate and set Join table from table catalog, schema, name, alias, condition and join type |
| readQuery(String query)                                                                                      | Load JdbcSelectFactory from native query                                                     |
| print()                                                                                                      | Print log                                                                                    |
| print(Logger log)                                                                                            | Print log with custom logger                                                                 |
| generateQuery()                                                                                              | Get result query from factory                                                                |
| generateDefinition()                                                                                         | Generate QueryDefinition class from factory                                                  |

#### JdbcUpdateFactory

| METHOD                                                                                                       | DESCRIPTION                                                                                  |
|--------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| withSchema(String schema)                                                                                    | Sets the schema of the table                                                                 |
| withCatalog(String catalog)                                                                                  | Sets the catalog of the table                                                                |
| withAlias(String alias)                                                                                      | Sets alias of the table                                                                      |
| withWhere(String where)                                                                                      | Sets condition of the update query                                                           |
| withFromTable(TableDefinition tableDefinition)                                                               | Sets From table from definition                                                              |
| withFromTable(String table)                                                                                  | Generate and set From table from table name                                                  |
| withFromTable(String catalog, String schema, String table)                                                   | Generate and set From table from table catalog, schema and name                              |
| withFromTable(String catalog, String schema, String table, String alias)                                     | Generate and set From table from table catalog, schema, name and alias                       |
| withJoinTable(JoinTableDefinition tableDefinition)                                                           | Sets Join table from definition                                                              |
| withJoinTable(JoinTableDefinition[] tableDefinitions)                                                        | Sets Join tables from definitions                                                            |
| withJoinTable(String table)                                                                                  | Generate and set Join table from table name                                                  |
| withJoinTable(String table, JdbcJoinTable.Join join)                                                         | Generate and set Join table from table name and join type                                    |
| withJoinTable(String table, String on, JdbcJoinTable.Join join)                                              | Generate and set Join table from table name, condition and join type                         |
| withJoinTable(String table, String alias, String on, JdbcJoinTable.Join join)                                | Generate and set Join table from table name, alias, condition and join type                  |
| withJoinTable(String schema, String table, String alias, String on, JdbcJoinTable.Join join)                 | Generate and set Join table from table schema, name, alias, condition and join type          |
| withJoinTable(String catalog, String schema, String table, String alias, String on, JdbcJoinTable.Join join) | Generate and set Join table from table catalog, schema, name, alias, condition and join type |
| readQuery(String query)                                                                                      | Load JdbcUpdateFactory from native query                                                     |
| print()                                                                                                      | Print log                                                                                    |
| print(Logger log)                                                                                            | Print log with custom logger                                                                 |
| generateUpdateQuery()                                                                                        | Get result update query from factory                                                         |
| generateDefinition()                                                                                         | Generate UpdateDefinition class from factory                                                 |

### Example

#### Interface

```java
public interface UserManualRepository {
    User queryOne(Long id);

    JdbcPage<User> paginationAll(JdbcPageRequest pageRequest);

    int update(Long id);
    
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