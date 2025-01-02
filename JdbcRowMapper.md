#### Component definition
```java
@Component
public class EmployeeRowMapper extends JdbcRowMapper<Employee> {
    
    protected EmployeeAndSalaryRowMapper() {
        super(Employee.class);
    }

    //Optional
    @Override
    protected void mapClass(ResultSet rs, Employee entity, int rowNumber) throws SQLException {
    }

    //Optional
    @Override
    public Employee mapRow(ResultSet rs, int rowNumber) throws SQLException {
        return super.mapRow(rs, rowNumber);
    }
}
```

#### Use
```java
@JdbcRepository
public interface EmployeeRepository {

    @JdbcQuery(value = "select * from sch_test.employee", mapper = EmployeeRowMapper.class)
    List<Employee> getAll();
}
```