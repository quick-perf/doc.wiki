Verifies that the executed queries use bind parameters. The test fails if a query has a parameter value written directly in the SQL text (an inlined parameter), for example `WHERE isbn = '978-0321356680'` instead of `WHERE isbn = ?`. The console then displays the following message, followed by the executed queries:
```
[PERF] Query without bind parameters
```

Since QuickPerf 1.2.0, this annotation replaces the deprecated [@DisableQueriesWithoutBindParameters](./@DisableQueriesWithoutBindParameters), with the same verification.

Bind parameters are an essential feature to prevent SQL injections and can help improve performance: <br>
- https://blogs.oracle.com/sql/improve-sql-query-performance-by-using-bind-variables <br>
- https://use-the-index-luke.com/sql/where-clause/bind-parameters
- https://dzone.com/articles/why-sql-bind-variables-are-important-for-performan

In the case of skewed data, sharing a query execution plan with several executions may not be the best choice, as explained in [this article](https://medium.com/@FranckPachot/postgresql-bind-variable-peeking-fb4be4942252).

We recommend configuring _ExpectNoInlinedParameters_ annotation with a [global scope](QuickPerf#annotation-scopes) to prevent SQL injections and because, most of the time, bind parameters have a positive effect on performance.

You can disable it on a test class or a test method with [@AllowInlinedParameters](./@AllowInlinedParameters).

### :mag_right: Example
Configuration of _ExpectNoInlinedParameters_ with a [global scope](QuickPerf#annotation-scopes).

⚠️ *The class implementing `SpecifiableGlobalAnnotations` has to be in the `org.quickperf` package.*

```java
package org.quickperf;

import org.quickperf.config.SpecifiableGlobalAnnotations;
import org.quickperf.sql.annotation.SqlAnnotationBuilder;

import java.lang.annotation.Annotation;
import java.util.Arrays;
import java.util.Collection;

public class QuickPerfConfiguration implements SpecifiableGlobalAnnotations {

    public Collection<Annotation> specifyAnnotationsAppliedOnEachTest() {

        return Arrays.asList(
                SqlAnnotationBuilder.expectNoInlinedParameters()
        );

    }

}
```
