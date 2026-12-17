Cancels behavior of [@ExpectNoStatements](./@ExpectNoStatements). It also cancels the deprecated [@DisableStatements](./@DisableStatements).

Since QuickPerf 1.2.0, this annotation replaces the deprecated [@EnableStatements](./@EnableStatements).

### :wrench: Elements
|Name     |Type   | Meaning                                                           | Default value  |
| --------|:-----:|:------------------------------------------------------------------|:--------------:|
| comment | String|To comment on the reason why [java.sql.Statement](https://docs.oracle.com/en/java/javase/11/docs/api/java.sql/java/sql/Statement.html) is allowed.|     ""         |

### :mag_right: Example
```java
    @AllowStatements(comment = "Executes a DDL script")
    @Test
    public void execute() {
        ...
    }
```
