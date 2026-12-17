⚠️ **Deprecated since QuickPerf 1.2.0.** Use [@ExpectNoInlinedParameters](./@ExpectNoInlinedParameters) instead, and `SqlAnnotationBuilder.expectNoInlinedParameters()` instead of `SqlAnnotationBuilder.disableQueriesWithoutBindParameters()`. Both annotations do the same verification: if both apply to a test, QuickPerf verifies it once. [@AllowInlinedParameters](./@AllowInlinedParameters) and the deprecated [@EnableQueriesWithoutBindParameters](./@EnableQueriesWithoutBindParameters) cancel both.

The test will fail if a query without bind parameters is found.<br>

Bind parameters are an essential feature to prevent SQL injections and can help improve performance: <br>
- https://blogs.oracle.com/sql/improve-sql-query-performance-by-using-bind-variables <br>
- https://use-the-index-luke.com/sql/where-clause/bind-parameters
- https://dzone.com/articles/why-sql-bind-variables-are-important-for-performan

In the case of skewed data, sharing a query execution plan with several executions may not be the best choice, as explained in [this article](https://medium.com/@FranckPachot/postgresql-bind-variable-peeking-fb4be4942252).

Configure [@ExpectNoInlinedParameters](./@ExpectNoInlinedParameters) with a [global scope](QuickPerf#annotation-scopes) instead: its page shows an example.

You can disable the global scope _DisableQueriesWithoutBindParameters_ (or _ExpectNoInlinedParameters_) by adding the [@AllowInlinedParameters](./@AllowInlinedParameters) annotation on specific test classes or methods. The deprecated [@EnableQueriesWithoutBindParameters](./@EnableQueriesWithoutBindParameters) annotation still works.
