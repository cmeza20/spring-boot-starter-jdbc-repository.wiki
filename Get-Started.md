## Dependencies ##

* **Java 17 or higher**
* **Spring Boot: 3.0.0 or higher**

## Maven Integration ##

```xml

<dependency>
    <groupId>com.cmeza</groupId>
    <artifactId>spring-boot-starter-jdbc-repository</artifactId>
    <version>3.0.0</version>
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

    //Optional: for manual configuration
    @Bean
    @ConfigurationProperties("spring.datasource")
    public DataSourceProperties dataSourceProperties() {
        return new DataSourceProperties();
    }

    //Optional: for manual configuration
    @Bean
    public DataSource datasource(DataSourceProperties dataSourceProperties) {
        return dataSourceProperties.initializeDataSourceBuilder().build();
    }

}
```