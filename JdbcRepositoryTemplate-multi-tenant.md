#### Configuration

Example: We define the beans of JdbcRepositoryTemplate, one for MySql and another for SqlServer

```java
@Configuration
public class AppConfig {
    
    //MySql properties
    @Bean
    @ConfigurationProperties("spring.datasource.mysql")
    public DataSourceProperties mysqlDataSourceProperties() {
        return new DataSourceProperties();
    }

    //SqlServer properties
    @Bean
    @ConfigurationProperties("spring.datasource.sqlserver")
    public DataSourceProperties sqlserverDataSourceProperties() {
        return new DataSourceProperties();
    }

    //MySql datasource
    @Bean
    public DataSource mysqlDataSource() {
        return mysqlDataSourceProperties().initializeDataSourceBuilder().build();
    }

    //SqlServer datasource
    @Bean
    public DataSource sqlserverDataSource() {
        return sqlserverDataSourceProperties().initializeDataSourceBuilder().build();
    }

    //MySql JdbcRepositoryTemplate
    @Bean("mysqlRepositoryTemplate")
    public JdbcRepositoryTemplate mysqlRepositoryTemplate() {
        return new JdbcRepositoryTemplate(mysqlDataSource());
    }

    //SqlServer JdbcRepositoryTemplate
    @Bean("sqlserverRepositoryTemplate")
    public JdbcRepositoryTemplate sqlserverRepositoryTemplate() {
        return new JdbcRepositoryTemplate(sqlserverDataSource());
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