## Get Started

## Dependencies ##

* **Java >= 8**
* **spring-boot-starter-parent < 3.0.0**

## Maven Integration ##

```xml

<dependency>
    <groupId>com.cmeza</groupId>
    <artifactId>spring-boot-starter-jdbc-repository</artifactId>
    <version>1.0.0</version>
</dependency>
```

## Manual Configuration ##
#### Not required if AutoConfiguration is used ####

```java
@Configuration
public class AppConfig {
    
  @Bean
  public NamedParameterJdbcTemplate namedParameterJdbcTemplate(DataSource dataSource) {
    return new NamedParameterJdbcTemplate(dataSource);
  }

  @Primary
  @Bean("jdbcRepositoryTemplate")
  public JdbcRepositoryTemplate jdbcRepositoryTemplate(DataSource dataSource) {
    return new JdbcRepositoryTemplate(dataSource);
  }
  
}
```