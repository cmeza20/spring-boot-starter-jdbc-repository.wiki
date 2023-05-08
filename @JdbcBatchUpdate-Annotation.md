```java
@JdbcRepository
public interface UserRepository {

  @JdbcBatchUpdate(value = "insert into user(name, lastname) values (:name, :lastname)")
  int[] usersInsert(List<User> temps);

  @JdbcBatchUpdate(value = "delete from user where id in :ids")
  void deleteUsers(List<Integer> ids);
  
}
```

###### _Supports return values of type: INT[], INTEGER[] AND VOID_ ######

| ATTRIBUTE      | TYPE     | REQUIRED | DEFAULT VALUE | DESCRIPTION                                                                                   |
|----------------|----------|----------|---------------|-----------------------------------------------------------------------------------------------|
| value          | String   | YES      |               | Native query                                                                                  |
| loggeable      | Boolean  | NOT      | FALSE         | Print information about the method and its result to the console, at the method level         |