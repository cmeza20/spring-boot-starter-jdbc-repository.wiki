#### Component definition
```java
@Component
public class EmployeeAndSalaryRecordRowMapper extends JdbcRecordRowMapper<EmployeeRecord> {
    protected EmployeeAndSalaryRecordRowMapper () {
        super(EmployeeRecord.class);
    }

    @Override
    protected void mapRecord(ResultSet rs, Attributes attributes, int rowNumber) throws SQLException {
        super.mapRecord(rs, attributes, rowNumber);
    }

    @Override
    public EmployeeRecord mapRow(ResultSet rs, int rowNumber) throws SQLException {
        return super.mapRow(rs, rowNumber);
    }
}
```

#### Use
```java
@JdbcRepository
public interface EmployeeRepository {

    @JdbcJoinTable(table = "salary", alias = "s", on = "s.employee_id = e.id", join = JdbcJoinTable.Join.INNER)
    @JdbcQuery(table = "employee", alias = "e", where = "e.id = :id", mapper = EmployeeAndSalaryRecordRowMapper.class)
    EmployeeRecord getOneEmployeeRecordWithConditionAndComplexRowMapper(Integer id);
}
```