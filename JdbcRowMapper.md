#### Component definition
```java
@Component
public class UserRowMapper extends JdbcRowMapper<User> {
    
    public UserRowMapper() {
        super(User.class);
    }

    @Override
    public User mapRow(ResultSet rs, int rowNumber) throws SQLException {
        //Add, modify, or replace values
        return super.mapRow(rs, rowNumber);
    }
}
```

#### Use
```java
@JdbcRepository
public interface UserRepository {

    @JdbcQuery(value = "select * from user", mapper = UserRowMapper.class)
    List<User> getAll();
}
```