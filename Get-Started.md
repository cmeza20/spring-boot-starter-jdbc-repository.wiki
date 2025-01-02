## Dependencies ##

* **Java >= 8**

## Maven Integration ##

```xml

<dependency>
    <groupId>com.cmeza</groupId>
    <artifactId>spring-boot-starter-jdbc-repository</artifactId>
    <version>2.0.0</version>
</dependency>
```

## Minimal dependencies ##
- @EnableJdbcRepositories annotation and DataSource bean

```java
@EnableJdbcRepositories
@SpringBootApplication
public class SpringBootStarterJdbcRepositoryTestApplication {

    public static void main(String[] args) {
        SpringApplication.run(SpringBootStarterJdbcRepositoryTestApplication.class, args);
    }

    @Bean
    @ConfigurationProperties("spring.datasource")
    public DataSourceProperties dataSourceProperties() {
        return new DataSourceProperties();
    }

    @Bean
    public DataSource datasource(DataSourceProperties dataSourceProperties) {
        return dataSourceProperties.initializeDataSourceBuilder().build();
    }

}
```