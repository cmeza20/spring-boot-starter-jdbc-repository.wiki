```yml
spring:
  jdbc:
    repository:
      sql-folder: classpath:/jdbc/**
      loggeable: true
      only-declared-methods: false
      only-method-declared-annotations: false
      only-parameter-declared-annotations: false
      naming-strategy: com.cmeza.spring.jdbc.repository.naming.NoOpNamingStrategy

```


| ATTRIBUTE                                                  | TYPE    | DEFAULT VALUE      | DESCRIPTION                                                                           |
|------------------------------------------------------------|---------|--------------------|---------------------------------------------------------------------------------------|
| spring.jdbc.repository.sql-folder                          | String  | classpath:/jdbc/** | Folder where the files with reference to sql will be stored                           |
| spring.jdbc.repository.loggeable                           | Boolean | FALSE              | Print information about the method and its result to the console, at the global level |
| spring.jdbc.repository.only-declared-methods               | Boolean | FALSE              | If it is changed to "true" you will not get inherited methods                         |
| spring.jdbc.repository.only-method-declared-annotations    | Boolean | FALSE              | If it is changed to "true" you will not get annotations inherited from the method     |
| spring.jdbc.repository.only-parameter-declared-annotations | Boolean | FALSE              | If it is changed to "true" you will not get annotations inherited from the parameter  |
| spring.jdbc.repository.naming-strategy | NamingStrategy.class | NoOpNamingStrategy.class | Strategy to convert parameter/column names globally |


"**spring.jdbc.repository.sql-folder**", the path can be a location external to the project, example: "file:/home/sql/**"