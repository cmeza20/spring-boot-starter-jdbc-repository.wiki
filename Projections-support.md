#### Domain
```java
public interface MinimalUser {
    Integer getUserId(); 
    String getUserName(); 
}

//With custom implementation
public class MinimalUserImpl implements MinimalUser {
    private Integer userId; 
    private String userName;
    
    //Getters / Setters
}
```

#### Component definition
```java
//Only with custom implementation
@Component
public class MinimalUserProjectionSupport implements JdbcProjectionSupport<MinimalUser, MinimalUserImpl> {
    @Override
    public MinimalUser constructMappedInstance(ResultSet resultSet, TypeConverter typeConverter) throws SQLException {
        //Initialize class
        return new MinimalUserImpl();
    }

    @Override
    public void mapRow(MinimalUserImpl obj, ResultSet rs, int rowNumber) throws SQLException {
        //Add, modify, or replace values
        obj.setUserId(rs.getInt("id"));
        obj.setUserName(rs.getString("name"));
    }
}
```


#### Use
```java
@JdbcRepository
public interface UserRepository {

    @JdbcQuery(value = "select * from user where id = :id")
    MinimalUser getMinimalUser(Long id);
}
```