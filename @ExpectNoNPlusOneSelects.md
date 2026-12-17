Verifies that the code doesn't execute [N+1 selects](Easily-detect-and-fix-N-plus-One-SELECT-with-QuickPerf). QuickPerf detects them as the same SELECT statements executed with different parameter values (see the example below). If so, the test fails.

Since QuickPerf 1.2.0, this annotation replaces the deprecated [@DisableSameSelectTypesWithDifferentParamValues](./@DisableSameSelectTypesWithDifferentParamValues), with the same verification.

We recommend configuring it with a [global scope](QuickPerf#annotation-scopes). You can disable it on a test class or a test method with [@AllowNPlusOneSelects](./@AllowNPlusOneSelects).

The same SELECT statement executed several times with the same parameter values does not make the test fail: [@ExpectNoDuplicateSelects](./@ExpectNoDuplicateSelects) detects it.

### :mag_right: Example
A test using the _ExpectNoNPlusOneSelects_ annotation and generating the statements below will fail.

```sql
    select
        team0_.id as id1_1_0_,
        team0_.name as name2_1_0_
    from
        Team team0_
    where team0_.id=?

    Params:[(1)]
```

```sql
    select
        team0_.id as id1_1_0_,
        team0_.name as name2_1_0_
    from
        Team team0_
    where
        team0_.id=?

    Params:[(2)]
```

The console displays the following message, followed by the executed queries:
```
[PERF] Same SELECT types with different parameter values

💣 You may have even more select statements with production data.
Be careful with the cost of JDBC roundtrips: https://blog.jooq.org/2017/12/18/the-cost-of-jdbc-server-roundtrips/

💡 Perhaps you are facing an N+1 select issue
...
```
QuickPerf displays the 💡 part when it detects Hibernate or Micronaut Data. It proposes ways to fix the N+1 select: see [Easily fix N+1 selects with QuickPerf](Easily-detect-and-fix-N-plus-One-SELECT-with-QuickPerf#easily-fix-n1-selects-with-quickperf).

### :mag_right: Global scope configuration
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
                SqlAnnotationBuilder.expectNoNPlusOneSelects()
        );

    }

}
```
