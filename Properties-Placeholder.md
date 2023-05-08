
To see the definition of the sql folder see: [Properties](https://github.com/cmeza20/spring-boot-starter-jdbc-repository/wiki/Properties)

#### File Support
- .properties
- .yml
- .sql


#### Use
```java
@JdbcRepository
public interface UserRepository {

    // Using properties
    @JdbcQuery(value = "${query.user.getUserById}")
    User getUser1(Long id);

    // Using .sql file
    @JdbcUpdate(value = "file:/userBatchProcess.sql")
    int processUsers();

    // Using .sql file
    @JdbcQuery(value = "file:/getDeletedUsers.sql")
    List<User> deletedUsers();
}
```

#### SQL folder example
```
* resources
 * jdbc
    - user-query.properties
    - person-query.yml
    * sql
        - userBatchProcess.sql
        - getDeletedUsers.sql
```
