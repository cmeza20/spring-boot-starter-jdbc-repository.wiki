```yml
spring:
  jdbc:
    repository:
      sql-folder: classpath:/jdbc/**
      loggable: true
      only-declared-methods: false
      only-method-declared-annotations: false
      only-parameter-declared-annotations: false
      naming-strategy: com.cmeza.spring.jdbc.repository.naming.NoOpNamingStrategy
      dsl:
        [CLASS REPOSITORY]
          [METHOD NAME]
            [Annotation Type]


```


| ATTRIBUTE                                                  | TYPE    | DEFAULT VALUE      | DESCRIPTION                                                                           |
|------------------------------------------------------------|---------|--------------------|---------------------------------------------------------------------------------------|
| spring.jdbc.repository.sql-folder                          | String  | classpath:/jdbc/** | Folder where the files with reference to sql will be stored                           [Patterns Documentation](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/core/io/support/PathMatchingResourcePatternResolver.html)|
| spring.jdbc.repository.loggeable                           | Boolean | FALSE              | Print information about the method and its result to the console, at the global level |
| spring.jdbc.repository.only-declared-methods               | Boolean | FALSE              | If it is changed to "true" you will not get inherited methods                         |
| spring.jdbc.repository.only-method-declared-annotations    | Boolean | FALSE              | If it is changed to "true" you will not get annotations inherited from the method     |
| spring.jdbc.repository.only-parameter-declared-annotations | Boolean | FALSE              | If it is changed to "true" you will not get annotations inherited from the parameter  |
| spring.jdbc.repository.naming-strategy | NamingStrategy.class | NoOpNamingStrategy.class | Strategy to convert parameter/column names globally |
| spring.jdbc.repository.dsl | Map | | Hierarchy of classes in map form |
| spring.jdbc.repository.dsl.[CLASS REPOSITORY] | Map | | Hierarchy of methods of the class |
| spring.jdbc.repository.dsl.[CLASS REPOSITORY].[Annotation Type] | DslProperties.class | | Specify which annotation represents the DSL: call, execute, function, insert, pagination, procedure, query, raw-pagination, raw-query, raw-update, update |


"**spring.jdbc.repository.sql-folder**", the path can be a location external to the project, example: "file:/home/sql/**"