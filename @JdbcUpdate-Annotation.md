```java
@JdbcRepository
public interface UserRepository {
  
  //Returns number of records affected   
  @JdbcUpdate(value = "update user set name = :name where id = :id")
  int userUpdate(String name, Long id);
  
  //Returns a "KeyHolder" object with the Id(s) declared in the "keyColumnNames" attribute
  @JdbcUpdate(value = "insert into user(name, lastname) values (:name, :lastname)", keyColumnNames = "id")
  KeyHolder userInsert(String name, String lastname);

  //Method that does not return any value
  @JdbcUpdate(value = "truncate user")
  void usersTruncate();
  
}
```

###### _Supports return values of type: VOID, INTEGER, INT, and KEYHOLDER_ ######

| ATTRIBUTE      | TYPE     | REQUIRED | DEFAULT VALUE | DESCRIPTION                                                                                   |
|----------------|----------|----------|---------------|-----------------------------------------------------------------------------------------------|
| value          | String   | YES      |               | Native query                                                                                  |
| keyColumnNames | String[] | NOT      | []            | Name of the IDs that will return their value, it is used when the return value is a KeyHolder |
| loggeable      | Boolean  | NOT      | FALSE         | Print information about the method and its result to the console, at the method level         |
