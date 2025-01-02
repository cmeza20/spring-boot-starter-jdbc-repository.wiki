```java

@JdbcRawCountQuery("select count(1) from sch_test.employee where id <= :max")
@JdbcRawPagination(value = "select * from sch_test.employee where id <= :max")
JdbcPage<EmployeeProjection> paginationEmployeeCountQuery(Integer max, JdbcPageRequest pageRequest);
```

###### _Can only be used in conjunction with @JdbcPagination or @JdbcRawPagination_ ######

| ATTRIBUTE | TYPE   | REQUIRED | DEFAULT VALUE | DESCRIPTION        |
|-----------|--------|----------|---------------|--------------------|
| value     | String | YES      |               | Native count query |                                                       |
