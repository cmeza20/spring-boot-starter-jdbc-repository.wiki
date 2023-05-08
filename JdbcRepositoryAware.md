```java
@Component
public class CustomUserConfiguration implements JdbcRepositoryAware {

    @Override
    public void setPropertiesResolver(JdbcPropertyResolver propertiesResolver) {
        //Gets a reference to JdbcPropertyResolver, see Properties Placeholder
    }

    @Override
    public void setJdbcRepositoryTemplate(JdbcRepositoryTemplate jdbcRepositoryTemplate) {
        //Gets a parent reference to JdbcRepositoryTemplate, see JdbcRepositoryTemplate
    }

    @Override
    public void setJdbcRepositoryTemplate(Map<String, JdbcRepositoryTemplate> jdbcRepositoryTemplates) {
        //Gets all JdbcRepositoryTemplate references, see multi tenant
    }
}
```


| METHOD                    | DESCRIPTION                                                                                                                                    |
|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| setPropertiesResolver     | Returns an instance of JdbcPropertyResolver                                                                                                    |
| setJdbcRepositoryTemplate | [JdbcRepositoryTemplate](https://github.com/cmeza20/spring-boot-starter-jdbc-repository/wiki/JdbcRepositoryTemplate)                           |
| setJdbcRepositoryTemplate | [JdbcRepositoryTemplate multi tenant](https://github.com/cmeza20/spring-boot-starter-jdbc-repository/wiki/JdbcRepositoryTemplate-multi-tenant) |
