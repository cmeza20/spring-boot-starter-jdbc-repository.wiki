- The @Parameter annotation defines attributes for the return parameter of the function/procedure.

```java

@JdbcFunction(name = "fn_employee_names_by_id_with_out_parameters", outParameters = {
        @Parameter(value = "out_first_name", type = Types.VARCHAR),
        @Parameter(value = "out_last_name", type = Types.VARCHAR)
})
Map<String, Object> functionEmployeeNamesWithOutParameters(Integer id);
```

| ATTRIBUTE | TYPE   | REQUIRED | DEFAULT VALUE | DESCRIPTION                                                                                                                                                                     |
|-----------|--------|----------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| value     | String | YES      |               | Parameter name                                                                                                                                                                  |
| type      | int    | YES      |               | See the values in java.sql.Types                                                                                                                                                |
| order     | int    | NOT      | 0             | The order defines the position that the return parameter will have among the input parameters, when indicating a position already occupied, the subsequent parameters are moved |

