#### Configuration

Example: We define the beans of JdbcRepositoryTemplate, one for MySql and another for SqlServer

```java
@Configuration
public class AppConfig {
    
    @Bean("sqlServerRepositoryTemplate")
    public JdbcRepositoryTemplate sqlServerRepositoryTemplate(@Qualifier("sqlServerDatasource") DataSource dataSource) {
        return new JdbcRepositoryTemplate(dataSource);
    }

    @Bean("mysqlRepositoryTemplate")
    public JdbcRepositoryTemplate mysqlRepositoryTemplate(@Qualifier("mysqlDatasource") DataSource dataSource) {
        return new JdbcRepositoryTemplate(dataSource);
    }
}
```

#### JdbcRepositoryTemplate default bean
```java
@JdbcRepository
public interface UserRepository {
    // Methods
}
```

#### sqlServerRepositoryTemplate bean
```java
@JdbcRepository(repositoryTemplateBeanName = "sqlServerRepositoryTemplate")
public interface UserSqlServerRepository {
    // Methods
}
```

#### mysqlRepositoryTemplate bean
```java
@JdbcRepository(repositoryTemplateBeanName = "mysqlRepositoryTemplate")
public interface UserMysqlRepository {
    // Methods
}
```