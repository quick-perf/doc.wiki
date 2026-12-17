Cancels behavior of [@ExpectNoInlinedParameters](./@ExpectNoInlinedParameters). It also cancels the deprecated [@DisableQueriesWithoutBindParameters](./@DisableQueriesWithoutBindParameters).

Since QuickPerf 1.2.0, this annotation replaces the deprecated [@EnableQueriesWithoutBindParameters](./@EnableQueriesWithoutBindParameters).

See the [PostgreSQL “bind variable peeking”](https://medium.com/@FranckPachot/postgresql-bind-variable-peeking-fb4be4942252) paper from Franck Pachot.

### :wrench: Elements
|Name     |Type    | Meaning                                                                       | Default value  |
| --------|:------:|:------------------------------------------------------------------------------|:--------------:|
| comment | String |To comment on the reason why SQL queries with inlined parameters are allowed.  |      ""        |

### :mag_right: Example
```java
@AllowInlinedParameters(comment = "Skewed data")
@Test
public void execute() {
   ...
}
```
