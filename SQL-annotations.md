# 🚩 Table of contents

[How to promote performance with SQL annotations?](#how-to-promote-performance-with-SQL-annotations)<br>

[Quickstart](#Quickstart)<br>

[Guidelines to use the SQL annotations](#Guidelines-to-use-the-SQL-annotations)

[Testcontainers](#Testcontainers)

[SQL executed on other threads and parallel tests](#sql-executed-on-other-threads-and-parallel-tests)

[Available SQL annotations](#Available-SQL-annotations)<br>

# How to promote performance with SQL annotations?
To promote performance at the beginning of application development, you can
* **Limit JDBC roundtrips**
  * [***Detect N+1 selects***](Easily-detect-and-fix-N-plus-One-SELECT-with-QuickPerf) by using [@ExpectSelect](./@ExpectSelect), [@ExpectMaxSelect](./@ExpectMaxSelect) or [@ExpectNoNPlusOneSelects](./@ExpectNoNPlusOneSelects)<br>
  * ***Detect JDBC batching disabled*** by using [@ExpectJdbcBatching](./@ExpectJdbcBatching)
  * ***Detect duplicate selects*** (the same SELECT statement executed with the same parameter values) by using [@ExpectNoDuplicateSelects](./@ExpectNoDuplicateSelects)

     ***[Why limit JDBC roundtrips?](https://blog.jooq.org/2017/12/18/the-cost-of-jdbc-server-roundtrips/)***

* **Limit fetched data**
  * ***Detect too many selected*** columns by using [@ExpectSelectedColumn](./@ExpectSelectedColumn) or [@ExpectMaxSelectedColumn](./@ExpectMaxSelectedColumn)<br><br>
***[Why limit the number of selected columns?](Why-limit-the-number-of-selected-columns)***
* **Reduce SQL queries execution time**
  * **Spot long queries** with [@ExpectMaxQueryExecutionTime](./@ExpectMaxQueryExecutionTime)
  * **Avoid SQL statements with inlined parameter values** (without bind parameters). Detect them by using [@ExpectNoInlinedParameters](./@ExpectNoInlinedParameters)
  * **Execute the queries with prepared statements**. Detect the use of `java.sql.Statement` by using [@ExpectNoStatements](./@ExpectNoStatements)
  * **Avoid SQL statements having a LIKE pattern starting with a wildcard**. Identify them by using [@DisableLikeWithLeadingWildcard](./@DisableLikeWithLeadingWildcard)
* **Avoid database connection leaks** by using [@ExpectNoConnectionLeak](./@ExpectNoConnectionLeak)
* ...


# Quickstart
## Configure QuickPerf for SQL annotations

:point_right: &nbsp;[**Spring (JUnit 4, JUnit 5, JUnit 6, TestNG)**](Spring)   &nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp; &nbsp; :point_right: [**JUnit 4**](JUnit-4) &nbsp; &nbsp; :point_right: [**JUnit 5**](JUnit-5#sql-annotations) &nbsp; &nbsp; :point_right: [**JUnit 6**](JUnit-6)

:point_right: &nbsp;[**Micronaut** &nbsp; *Preview/Example*](https://github.com/quick-perf/quickperf-examples#micronaut) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; :point_right: [**JUnit 5 example**](https://github.com/quick-perf/quickperf-examples/tree/master/hibernate-junit5) &nbsp; &nbsp; :point_right: [**JUnit 6 example**](https://github.com/quick-perf/quickperf-examples/tree/master/hibernate-junit6) &nbsp; &nbsp; :point_right: [**TestNG example**](https://github.com/quick-perf/quickperf-examples/tree/master/hibernate-testng)

## Check the configuration
You can add an annotation on a test method to make it fail. For example, add @ExpectSelect(0) on a test method that is supposed to send one or several selects to the database.

A SQL statement executed through several QuickPerf proxies is recorded once, for example with a `DataSource` built with `QuickPerfSqlDataSourceBuilder` in an application that also uses a QuickPerf Spring Boot starter or `QuickPerfProxyBeanPostProcessor`. With Spring, see also [DataSource beans delegating to other DataSources](Spring#datasource-beans-delegating-to-other-datasources). QuickPerf 1.2.0 no longer displays the `[WARNING] QuickPerf has built several datasource proxies` message.

QuickPerf depends on datasource-proxy 1.11.2. If your build declares or manages another version of `net.ttddyy:datasource-proxy`, use 1.10 or later: with an older version, the queries executed through nested QuickPerf proxies are recorded twice.

## Annotation scopes
You can use SQL annotations with a [global scope](#configure-global-annotations), a class scope, or a [method scope](#apply-sql-annotations-on-test-methods). [@ExpectInsert](./@ExpectInsert), [@ExpectUpdate](./@ExpectUpdate) and [@ExpectDelete](./@ExpectDelete) cannot be added on a test class: use them on test methods or with a global scope.

## Automatic framework detection
The SQL annotations automatically detect the presence of *Hibernate*, *Spring* and *Micronaut* frameworks. These annotations can propose solutions to get the expected behavior with these frameworks.

For example, QuickPerf displays the following message when an N+1 select is presumed, and Spring Data JPA is detected:
```
	* With Spring Data JPA, you may fix it by adding @EntityGraph(attributePaths = { "..." })
	  on repository method: https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html#jpa.entity-graph
```

# Guidelines to use the SQL annotations
[Configure global annotations](#Configure-global-annotations)<br>

[Disable global annotations at the method level](#Disable-global-annotations-at-the-method-level)<br>

[Apply SQL annotations on methods](#apply-sql-annotations-on-test-methods)<br>

## Configure global annotations

You may want to quickly promote performance without adding some SQL annotations on each test method. Or let's suppose that you add QuickPerf to an application having automatic tests. 

Annotations with a [*global scope*](QuickPerf#annotation-scopes), also called *global annotations*, apply to each test. Configuring SQL global annotations can allow you to detect and fix some performance-sensitive properties promptly.

We recommend configuring the following SQL global annotations:

|Annotation                                                                                          |Short description                                              |
| ---------------------------------------------------------------------------------------------------|---------------------------------------------------------------|
|[@ExpectNoNPlusOneSelects](./@ExpectNoNPlusOneSelects)                                              | No same SELECT statements with different parameter values => **_[N+1 select detection](Easily-detect-and-fix-N-plus-One-SELECT-with-QuickPerf)_**|
|[@ExpectJdbcBatching](./@ExpectJdbcBatching)                                                        | JDBC batching is enabled                                      |
|[@ExpectMaxQueryExecutionTime](./@ExpectMaxQueryExecutionTime)                                      | Max query execution time                                      |
|[@ExpectNoStatements](./@ExpectNoStatements)                                                        | No java.sql.Statement                                         |
|[@ExpectNoInlinedParameters](./@ExpectNoInlinedParameters)                                          | No inlined parameters: queries use bind parameters            |
|[@DisableLikeWithLeadingWildcard](./@DisableLikeWithLeadingWildcard)                                | Disables like with leading wildcard                            |
|[@ExpectNoConnectionLeak](./@ExpectNoConnectionLeak)                                                | Detects database connection leaks                              |

A _SqlAnnotationBuilder_ class allows you to configure SQL global annotations easily.


### :mag_right: Java code of recommended SQL global annotations

⚠ The class implementing `SpecifiableGlobalAnnotations` has to be in the `org.quickperf` package.

```java
package org.quickperf;

import org.quickperf.config.SpecifiableGlobalAnnotations;

import java.lang.annotation.Annotation;
import java.util.Arrays;
import java.util.Collection;

import static org.quickperf.sql.annotation.SqlAnnotationBuilder.*;

public class QuickPerfConfiguration implements SpecifiableGlobalAnnotations {

    public Collection<Annotation> specifyAnnotationsAppliedOnEachTest() {

        return Arrays.asList(

                // Can reveal some N+1 selects
                // https://blog.jooq.org/2017/12/18/the-cost-of-jdbc-server-roundtrips/
                expectNoNPlusOneSelects()

                // Sometimes, JDBC batching can be disabled with Hibernate:
                // https://abramsm.wordpress.com/2008/04/23/hibernate-batch-processing-why-you-may-not-be-using-it-even-if-you-think-you-are/
                // https://stackoverflow.com/questions/27697810/hibernate-disabled-insert-batching-when-using-an-identity-identifier
              , expectJdbcBatching()

                // https://use-the-index-luke.com/sql/where-clause/searching-for-ranges/like-performance-tuning
              , disableLikeWithLeadingWildcard()

                // Not relevant with an in-memory database used for testing purpose
              , expectMaxQueryExecutionTime(30)

              , expectNoStatements()

              , expectNoInlinedParameters()
              
              , expectNoConnectionLeak()

        );

    }

}
```

## Disable global annotations at the method level

### Disable some recommended global annotations

In some specific cases, you may want to disable some global annotations. You can use the following annotations to disable some [recommended global annotations](#Configure-global-annotations) for some test methods: 

|Annotation                                                                                        |Short description                                                                                                       |
| -------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
|[@AllowNPlusOneSelects](./@AllowNPlusOneSelects)                                                  |Cancels behavior of [@ExpectNoNPlusOneSelects](./@ExpectNoNPlusOneSelects)                                              |
|[@ExpectJdbcBatching(batchSize=0)](./@ExpectJdbcBatching)                                         |Replaces a global [@ExpectJdbcBatching](./@ExpectJdbcBatching) with a check that JDBC batching is disabled              |
|[@AllowStatements](./@AllowStatements)                                                            |Cancels behavior of [@ExpectNoStatements](./@ExpectNoStatements)                                                        |
|[@AllowInlinedParameters](./@AllowInlinedParameters)                                              |Cancels behavior of [@ExpectNoInlinedParameters](./@ExpectNoInlinedParameters)                                          |
|[@EnableLikeWithLeadingWildcard](./@EnableLikeWithLeadingWildcard)                                |Cancels behavior of [@DisableLikeWithLeadingWildcard](./@DisableLikeWithLeadingWildcard)                                |

The Allow annotations have an optional `comment` element, to explain why the test does not check the property. They also cancel the deprecated annotations that their Expect annotations replace, so you can use them with a global configuration that still uses a deprecated annotation: see [Deprecated annotations](#deprecated-annotations).


### Temporarily disable the global annotations
Suppose you are developing a new feature, perhaps with the help of *Test-Driven Development (TDD)*. The test may fail because the business property does not work. 
The test may also fail because of failing performance-related properties. 
We think it is easier to focus on the business behavior (the functional property), and after that to work on performance-related properties, to do one step at a time.
You can _temporarily_ disable QuickPerf global annotations by applying [@FunctionalIteration](core-annotations#functionaliteration), or [@DisableQuickPerf](core-annotations#disablequickperf), or [@DisableGlobalAnnotations](core-annotations#disableglobalannotations) at the method level.

## Apply SQL annotations on test methods

In addition to the performance properties verified by the global annotations, you can check others for some test methods.

The annotations added to the test methods can help to document the code. For example, by reading ```@ExpectSelect(1)``` annotation applied on a test method, you know that you expect exactly one select sent to the database.

Among all the SQL annotations, we suggest using the following ones on the test methods: 

|Annotation                                                    |Short description            |
| -------------------------------------------------------------|-----------------------------|
|[@ExpectJdbcQueryExecution](./@ExpectJdbcQueryExecution)      | JDBC query execution number |
|[@ExpectMaxQueryExecutionTime](./@ExpectMaxQueryExecutionTime)| Max query execution time    |                                 
|[@ExpectSelectedColumn](./@ExpectSelectedColumn)              | Selected columns number     |
|[@ExpectUpdatedColumn](./@ExpectUpdatedColumn)                | Updated columns number|
|[@ExpectMaxSelectedColumn](./@ExpectMaxSelectedColumn)        | Max selected columns number |
|[@ExpectMaxUpdatedColumn](./@ExpectMaxUpdatedColumn)          | Max updated columns         |
|[@ExpectSelect](./@ExpectSelect)                              | SELECT number               |
|[@ExpectInsert](./@ExpectInsert)                              | INSERT number               |
|[@ExpectUpdate](./@ExpectUpdate)                              | UPDATE number               |
|[@ExpectDelete](./@ExpectDelete)                              | DELETE number               |

# Testcontainers
[Testcontainers](https://www.testcontainers.org/) is useful to write tests with the same type of database used in production.

QuickPerf can work with Testcontainers.

Several project examples combining Testcontainers and QuickPerf are available [here](https://github.com/quick-perf/quickperf-examples#testcontainers
).

# SQL executed on other threads and parallel tests
While a test records SQL, QuickPerf records the SQL statements executed by the threads executing the test code, including a thread executing the test method because of a timeout (JUnit 4 `timeout`, JUnit 5 or JUnit 6 `@Timeout` on a separate thread, TestNG `timeOut`).

QuickPerf also records for this test the SQL statements executed by the other threads, called worker threads here: an `@Async` or `@Scheduled` executor, the threads of a web server started with `@SpringBootTest(webEnvironment = RANDOM_PORT)`, a JMS or Kafka listener, a gRPC handler, a virtual thread, a thread started by the test... The test does not need a dedicated JVM for that.

When tests are executed in parallel, each test records the SQL of its own threads, but QuickPerf cannot tell which test caused the SQL of a worker thread:
- If several QuickPerf tests are recording SQL when a worker thread executes SQL, QuickPerf records this SQL for each of them, and each of them fails, even if its SQL annotations look respected:
```
[PERF] Cross-test SQL contamination: QuickPerf cannot reliably attribute the SQL recorded for this test.
       SQL was executed on a thread that is not a QuickPerf test thread (a worker thread such as @Async, @Scheduled, Tomcat HTTP, JMS / Kafka listener, gRPC, virtual thread, ..., a thread started by a test, or the thread of a test not run by QuickPerf) while several QuickPerf tests were recording SQL, so this SQL was recorded for each of them.
       The SQL properties of this test cannot be verified, even if they look respected.
       Run this test in isolation (disable parallel execution), or annotate it with @HeapSize / @Xmx (or another JVM-forking annotation) to force a dedicated JVM; the QuickPerf JUnit 6 extension (quick-perf-junit6) and QuickPerfSqlTestNGListener do not support these annotations.
```
- If only one QuickPerf test is recording SQL, QuickPerf records the SQL of the worker threads for this test, without error, even when another test caused it. It also records for this test the SQL of the tests not executed by QuickPerf. For example, the SQL that a QuickPerf test without SQL annotations causes on a web server thread is recorded for the test recording SQL at that time.

The annotations that verify or analyze the SQL statements fail with the error above, for example [@ExpectSelect](./@ExpectSelect), [@ExpectNoNPlusOneSelects](./@ExpectNoNPlusOneSelects), [@ExpectJdbcBatching](./@ExpectJdbcBatching) or [@AnalyzeSql](./@AnalyzeSql). [@DisplaySql](./@DisplaySql), [@DisplaySqlOfTestMethodBody](./@DisplaySqlOfTestMethodBody) and [@ProfileConnection](./@ProfileConnection) display the SQL statements or the connection events of a worker thread for each test displaying them at that time, without error. [@ExpectNoConnectionLeak](./@ExpectNoConnectionLeak) checks only the connections obtained by the threads executing the test code, or by all the threads when the test runs in a dedicated JVM.

So execute the tests whose SQL runs on worker threads without parallel execution, for example by annotating their test class with `@Isolated` (JUnit 5.7 and later, JUnit 6). With `QuickPerfJUnitRunner` or `QuickPerfSpringRunner` (JUnit 4), `quick-perf-junit5`, or `QuickPerfTestNGListener` (`quick-perf-testng`), a JVM annotation such as [@HeapSize](JVM-annotations#heapsize) also isolates a test: QuickPerf executes it in a dedicated JVM. `quick-perf-junit6` never starts a dedicated JVM, and the TestNG tests extending `AbstractTestNGSpringContextTests`, executed by `QuickPerfSqlTestNGListener`, have no dedicated-JVM option either.

# Available SQL annotations

## All the SQL annotations
<table>
    <tbody>
       <tr>
            <td> <a href="./@ExpectSelect">@ExpectSelect</a> </td>
            <td> <a href="./@ExpectMaxSelect"> @ExpectMaxSelect</a> </td>
       </tr>      
        <tr>
            <td> <a href="./@ExpectSelectedColumn">@ExpectSelectedColumn</a> </td>
            <td> <a href="./@ExpectMaxSelectedColumn"> @ExpectMaxSelectedColumn</a> </td>
       </tr>     
       <tr>
            <td> <a href="./@ExpectUpdate">@ExpectUpdate</a> </td>
            <td> <a href="./@ExpectMaxUpdate">@ExpectMaxUpdate</a> </td>
       </tr>    
       <tr>
            <td> <a href="./@ExpectUpdatedColumn">@ExpectUpdatedColumn</a> </td>
            <td> <a href="./@ExpectMaxUpdatedColumn"> @ExpectMaxUpdatedColumn</a> </td>
       </tr>    
       <tr>
            <td> <a href="./@ExpectInsert">@ExpectInsert</a> </td>
            <td> <a href="./@ExpectMaxInsert"> @ExpectMaxInsert</a> </td>
       </tr>   
       <tr>
           <td> <a href="./@ExpectDelete">@ExpectDelete</a> </td>
           <td> <a href="./@ExpectMaxDelete">@ExpectMaxDelete</a> </td>
       </tr>   
       <tr>
            <td> <a href="./@DisplaySql">@DisplaySql</a> </td>
            <td> <a href="./@DisplaySqlOfTestMethodBody">@DisplaySqlOfTestMethodBody</a> </td>
       </tr>       
       <tr>
            <td> <a href="./@ExpectJdbcBatching">@ExpectJdbcBatching</a> </td>
            <td> <a href="./@ExpectMaxQueryExecutionTime">@ExpectMaxQueryExecutionTime</a> </td>
       </tr>
       <tr>
            <td> <a href="./@ExpectJdbcQueryExecution">@ExpectJdbcQueryExecution</a> </td>
            <td> <a href="./@ExpectMaxJdbcQueryExecution">@ExpectMaxJdbcQueryExecution</a> </td>
       </tr>
       <tr>
            <td> <a href="./@ExpectNoStatements">@ExpectNoStatements</a> </td>
            <td> <a href="./@AllowStatements">@AllowStatements</a> </td>
       </tr>
       <tr>
            <td> <a href="./@ExpectNoDuplicateSelects">@ExpectNoDuplicateSelects</a> </td>
            <td> <a href="./@AllowDuplicateSelects">@AllowDuplicateSelects</a> </td>
       </tr>             
       <tr>
            <td> <a href="./@ExpectNoNPlusOneSelects">@ExpectNoNPlusOneSelects</a> </td>
            <td> <a href="./@AllowNPlusOneSelects">@AllowNPlusOneSelects</a> </td>
       </tr>       
       <tr>
            <td> <a href="./@DisableLikeWithLeadingWildcard">@DisableLikeWithLeadingWildcard</a> </td>
            <td> <a href="./@EnableLikeWithLeadingWildcard">@EnableLikeWithLeadingWildcard</a> </td>
       </tr>       
       <tr>
            <td> <a href="./@ExpectNoInlinedParameters">@ExpectNoInlinedParameters</a> </td>
            <td> <a href="./@AllowInlinedParameters">@AllowInlinedParameters</a> </td>
       </tr>
       <tr>
            <td> <a href="./@ExpectNoConnectionLeak">@ExpectNoConnectionLeak</a> </td>
            <td> <a href="./@ProfileConnection">@ProfileConnection</a> </td>
       </tr>
       <tr>
            <td> <a href="./@AnalyzeSql">@AnalyzeSql</a> </td>
            <td> </td>
       </tr>            
    </tbody>
</table>

## SELECT statements

|Annotation                                                                                |Short description                                              |
| -----------------------------------------------------------------------------------------|---------------------------------------------------------------|
|[@ExpectSelect](./@ExpectSelect)                                                          | SELECT number                                                 |
|[@ExpectMaxSelect](./@ExpectMaxSelect)                                                    | Max SELECT number                                             |
|[@ExpectSelectedColumn](./@ExpectSelectedColumn)                                          | Selected columns number                                       |
|[@ExpectMaxSelectedColumn](./@ExpectMaxSelectedColumn)                                    | Max selected columns number                                   |
|[@ExpectNoDuplicateSelects](./@ExpectNoDuplicateSelects)                                  | No duplicate selects: same SELECT statements with the same parameter values |
|[@AllowDuplicateSelects](./@AllowDuplicateSelects)                                        | Allows duplicate selects                                       |
|[@ExpectNoNPlusOneSelects](./@ExpectNoNPlusOneSelects)                                    | No N+1 selects: same SELECT statements with different parameter values |
|[@AllowNPlusOneSelects](./@AllowNPlusOneSelects)                                          | Allows N+1 selects                                             |

## INSERT statements

|Annotation                            |Short description       |
| -------------------------------------|------------------------|
|[@ExpectInsert](./@ExpectInsert)      | INSERT number          |
|[@ExpectMaxInsert](./@ExpectMaxInsert)| Max INSERT number      |

## DELETE statements

|Annotation                            |Short description |
| -------------------------------------|------------------|
|[@ExpectDelete](./@ExpectDelete)      | DELETE number    |
|[@ExpectMaxDelete](./@ExpectMaxDelete)| Max DELETE number|

## UPDATE statements

|Annotation                                          |Short description          | 
| ---------------------------------------------------|---------------------------|
|[@ExpectUpdate](./@ExpectUpdate)                    | UPDATE number             |
|[@ExpectMaxUpdate](./@ExpectMaxUpdate)              | Max UPDATE number         |
|[@ExpectUpdatedColumn](./@ExpectUpdatedColumn)      | Updated columns number|
|[@ExpectMaxUpdatedColumn](./@ExpectMaxUpdatedColumn)| Max updated columns number    |

## Debug

|Annotation                                                  |Short description                        |
| -----------------------------------------------------------|-----------------------------------------|
|[@DisplaySql](./@DisplaySql)                                | Displays SQL                             |
|[@DisplaySqlOfTestMethodBody](./@DisplaySqlOfTestMethodBody)| Displays SQL executed in the test method body|

You can also use [@DisplayAppliedAnnotations](Core-annotations#DisplayAppliedAnnotations) in debug activity.

## Other

|Annotation                                                                     |Short description                       |
| ------------------------------------------------------------------------------|----------------------------------------|
|[@ExpectJdbcQueryExecution](./@ExpectJdbcQueryExecution)                       | JDBC query execution number            |
|[@ExpectMaxJdbcQueryExecution](./@ExpectMaxJdbcQueryExecution)                 | Max JDBC query execution number        |
|[@ExpectJdbcBatching](./@ExpectJdbcBatching)                                   | JDBC batching is enabled               |
|[@ExpectMaxQueryExecutionTime](./@ExpectMaxQueryExecutionTime)                 | Max query execution time               |
|[@ExpectNoStatements](./@ExpectNoStatements)                                   | No java.sql.Statement                  |
|[@AllowStatements](./@AllowStatements)                                         | Allows java.sql.Statement              |
|[@DisableLikeWithLeadingWildcard](./@DisableLikeWithLeadingWildcard)           | Disables like with leading wildcard    |
|[@EnableLikeWithLeadingWildcard](./@EnableLikeWithLeadingWildcard)             | Enables like with leading wildcard     |
|[@ExpectNoInlinedParameters](./@ExpectNoInlinedParameters)                     | No inlined parameters: queries use bind parameters |
|[@AllowInlinedParameters](./@AllowInlinedParameters)                           | Allows inlined parameters              |
|[@ExpectNoConnectionLeak](./@ExpectNoConnectionLeak)                           | Detects database connection leaks      |     
|[@ProfileConnection](./@ProfileConnection)                                     | Profiles connection                    |                        
|[@AnalyzeSql](./@AnalyzeSql)                                                   | Builds an analysis of the SQL executed in the test method |

## Deprecated annotations

These annotations are deprecated since QuickPerf 1.2.0. They still work, and do the same verifications as their replacements.

|Deprecated annotation|Replacement|SqlAnnotationBuilder method for a global scope|
|---|---|---|
|[@DisableSameSelectTypesWithDifferentParamValues](./@DisableSameSelectTypesWithDifferentParamValues)|[@ExpectNoNPlusOneSelects](./@ExpectNoNPlusOneSelects)|`disableSameSelectTypesWithDifferentParamValues()` -> `expectNoNPlusOneSelects()`|
|[@EnableSameSelectTypesWithDifferentParamValues](./@EnableSameSelectTypesWithDifferentParamValues)|[@AllowNPlusOneSelects](./@AllowNPlusOneSelects)| |
|[@DisableSameSelects](./@DisableSameSelects)|[@ExpectNoDuplicateSelects](./@ExpectNoDuplicateSelects)|`disableSameSelects()` -> `expectNoDuplicateSelects()`|
|[@EnableSameSelects](./@EnableSameSelects)|[@AllowDuplicateSelects](./@AllowDuplicateSelects)| |
|[@DisableStatements](./@DisableStatements)|[@ExpectNoStatements](./@ExpectNoStatements)|`disableStatements()` -> `expectNoStatements()`|
|[@EnableStatements](./@EnableStatements)|[@AllowStatements](./@AllowStatements)| |
|[@DisableQueriesWithoutBindParameters](./@DisableQueriesWithoutBindParameters)|[@ExpectNoInlinedParameters](./@ExpectNoInlinedParameters)|`disableQueriesWithoutBindParameters()` -> `expectNoInlinedParameters()`|
|[@EnableQueriesWithoutBindParameters](./@EnableQueriesWithoutBindParameters)|[@AllowInlinedParameters](./@AllowInlinedParameters)| |

You can migrate the global annotations and the test annotations separately:
- An Allow annotation cancels both its Expect annotation and the deprecated Disable annotation. A deprecated Enable annotation also cancels both.
- When a deprecated annotation and its replacement both apply to a test, for example the deprecated one with a global scope and the replacement on a test method, QuickPerf verifies the property once and reports it once.

[@DisableLikeWithLeadingWildcard](./@DisableLikeWithLeadingWildcard) and [@EnableLikeWithLeadingWildcard](./@EnableLikeWithLeadingWildcard) are not deprecated.