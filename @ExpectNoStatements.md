The _ExpectNoStatements_ annotation verifies that the queries are executed with a [java.sql.PreparedStatement](https://docs.oracle.com/en/java/javase/11/docs/api/java.sql/java/sql/PreparedStatement.html) or a [java.sql.CallableStatement](https://docs.oracle.com/en/java/javase/11/docs/api/java.sql/java/sql/CallableStatement.html). The test fails if a [java.sql.Statement](https://docs.oracle.com/en/java/javase/11/docs/api/java.sql/java/sql/Statement.html) executes a query, and the console displays the following message, followed by the executed queries:
```
[PERF] At least one Statement. Only PreparedStatement and CallableStatement were expected.
```

Since QuickPerf 1.2.0, this annotation replaces the deprecated [@DisableStatements](./@DisableStatements), with the same verification.

We recommend configuring this annotation with a [global scope](QuickPerf#annotation-scopes), with `SqlAnnotationBuilder.expectNoStatements()`. You can disable it on a test class or a test method with [@AllowStatements](./@AllowStatements).

### :mag_right: Example
```java
    @ExpectNoStatements
    @Test
    public void execute_queries_with_prepared_statements() {
        ...
    }
```
