#### Component definition
```java
@Component
public class TitleProjectionRowMapper extends JdbcProjectionRowMapper<TitleProjection> {

    protected TitleProjectionRowMapper() {
        super(TitleProjection.class);
    }
    
    //Optional
    @Override
    protected void mapPropertyDescriptor(ResultSet rs, PropertyDescriptor propertyDescriptor, ProjectionAttributes projectionAttributes, int rowNum) throws SQLException {
        super.mapPropertyDescriptor(rs, propertyDescriptor, projectionAttributes, rowNum);
    }

    //Optional
    @Override
    public TitleProjection mapRow(ResultSet rs, int rowNum) throws SQLException {
        return super.mapRow(rs, rowNum);
    }
}
```

#### Use
```java
@JdbcRepository
public interface TitleRepository {

    @JdbcQuery(value = "select * from sch_test.title", mapper = TitleProjectionRowMapper.class)
    List<TitleProjection> getAll();
}
```