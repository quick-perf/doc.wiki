# 🚩 Table of contents
[Dependencies](#Dependencies) <br> 

[QuickPerf test](#QuickPerf-test)

[SQL annotations](#sql-annotations)

[Dynamic Tests](#Dynamic-Tests) <br> 

[Parameterized and repeated tests](#parameterized-and-repeated-tests)

[Parallel execution](#parallel-execution)

[JUnit 6](#junit-6)

[Project examples](#Project-examples)


## Dependencies
⚠️ **_JUnit 5 >= 5.6.0 is required_**

`quick-perf-junit5` also runs on JUnit 6: see [JUnit 6](#junit-6).

You can use JUnit 5 and QuickPerf [BOM files](https://dzone.com/articles/the-bill-of-materials-in-maven).

In the case of Maven, you can add the following dependency management:

```xml
 <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.junit</groupId>
                <artifactId>junit-bom</artifactId>
                <version>5.7.0</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
            <dependency>
                <groupId>org.quickperf</groupId>
                <artifactId>quick-perf-bom</artifactId>
                <version>1.2.0</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
 </dependencyManagement>
```

The following JUnit 5 dependencies are required: 
```xml
  <dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-engine</artifactId>
    <scope>test</scope>
  </dependency>
  <dependency>
     <groupId>org.junit.platform</groupId>
     <artifactId>junit-platform-launcher</artifactId>
     <scope>test</scope>
  </dependency>
```
If you get a `java.lang.NoClassDefFoundError: org/junit/platform/launcher/core/LauncherDiscoveryRequestBuilder`, then the `junit-platform-launcher `dependency is missing.


You also need the following QuickPerf dependency:
```xml
 <dependency>
     <groupId>org.quickperf</groupId>
     <artifactId>quick-perf-junit5</artifactId>
     <scope>test</scope>
 </dependency>
```

You can now use the [core](Core-annotations) and [JVM](JVM-annotations) annotations, [*except the JVM profiling annotations*](JVM-annotations#Profile-or-check-your-JVM), by transforming the test class into a QuickPerf test class (see just below).

💡 Want to use [**SQL annotations**](SQL-annotations) with **Spring**? Please read [this](Spring#sql-annotations).

## QuickPerf test

A QuickPerf test executes QuickPerf annotations. With JUnit 5, you can transform your tests into QuickPerf tests in two ways.

### QuickPerfTest annotation
Add `@QuickPerfTest` (`org.quickperf.junit5.QuickPerfTest`) on the test classes.

### Automatically register QuickPerf extension
JUnit 5 can automatically register QuickPerf extension. So, with this mechanism, you don't have to add `QuickPerfTest` annotation on the test classes.

To enable the automatic extension registering, add a `junit-platform.properties` file in `src/test/resources`. After that, add the following line to this file:
```
junit.jupiter.extensions.autodetection.enabled=true
```

## SQL annotations

`quick-perf-junit5` does not bring the [SQL annotations](SQL-annotations). With Spring, see [Spring](Spring#sql-annotations).

Without Spring, add the following dependency, and use a `DataSource` proxied by QuickPerf, built with `QuickPerfSqlDataSourceBuilder.aDataSourceBuilder().buildProxy(dataSource)`, as with [JUnit 4](JUnit-4#sql-annotations):
```xml
 <dependency>
     <groupId>org.quickperf</groupId>
     <artifactId>quick-perf-sql-annotations</artifactId>
     <scope>test</scope>
 </dependency>
```

## Dynamic Tests
With JUnit 5, you can define a test method that generates other tests. This particular method is a test factory, creating dynamic tests.

You can use Quickperf annotations on test factory methods, be aware that in this case, 
the annotation applies to all dynamic tests created by the test factory method, not on the test factory method on itself.

The following example will fail:

```java
@ExpectSelect(2)
@TestFactory
public List<DynamicTest> execute_two_select_but_five_select_expected() {
    List<DynamicTest> dynamicTests = new ArrayList<>();
    dynamicTests.add(DynamicTest.dynamicTest("Dynamic test 1", () -> {
        Query query = entityManager.createQuery("FROM " + Book.class.getCanonicalName());
        query.getResultList();
    }));
    dynamicTests.add(DynamicTest.dynamicTest("Dynamic test 2", () -> {
        Query query = entityManager.createQuery("FROM " + Person.class.getCanonicalName());
        query.getResultList();
    }));
    return dynamicTests;
}
```

The `@ExpectSelect(2)` annotation will apply to both dynamic tests; as each generates only one query, you will have two failures (one for each test).
The correct usage would have been `@ExpectSelect(1)`.

Each dynamic test has its own measures, whether JUnit executes the dynamic tests one after the other or concurrently. QuickPerf measures neither the test factory method nor its `@BeforeEach` and `@AfterEach` methods.

Since QuickPerf 1.2.0, the [JVM annotations](JVM-annotations) (`@HeapSize`, `@JvmOptions`, `@MeasureHeapAllocation`, `@ProfileJvm`...) also work on a test factory method. QuickPerf executes each dynamic test in its own JVM, which executes the test factory method again, with its `@BeforeEach` and `@AfterEach` methods, and then only this dynamic test. So the test factory method has to provide the same dynamic tests and dynamic containers, in the same order, with the same display names, in every JVM:
* do not build them from `Set.of(...)`, `Map.of(...)`, a `HashSet` or random values;
* if they come from the methods of a class, sort these methods, for example by `Method.toString()`: `Class.getDeclaredMethods()` and `Class.getMethods()` return them in an order that changes from one JVM to another;
* do not put in a display name an `Object.toString()` that is not overridden, a time, a random value, a `@TempDir` path, or a text depending on `user.language` or `user.timezone`;
* the dedicated JVM does not get the system properties of the test JVM: set those that the test factory method, the display names or the conditions (`@EnabledIfSystemProperty`...) depend on with `@JvmOptions("-Dname=value")`.

Otherwise, the test fails with a message listing the possible causes.

## Parameterized and repeated tests

Since QuickPerf 1.2.0, with a [JVM annotation](JVM-annotations) (`@HeapSize`, `@JvmOptions`, `@MeasureHeapAllocation`, `@ProfileJvm`...), QuickPerf executes each invocation of a `@RepeatedTest`, a `@ParameterizedTest` or a `@ParameterizedClass` once, in its own JVM. Test methods with parameters (`TestInfo`, `@TempDir`...) are supported. Before QuickPerf 1.2.0, each JVM executed all the invocations of a `@RepeatedTest` or a `@ParameterizedClass`, so measures and failures could be reported for the wrong invocation, and a test method with parameters failed with a `JvmError`.

The dedicated JVM has to find the same invocation as the test JVM:
* the arguments source has to provide the same arguments, in the same order, in every JVM: do not use `Set.of(...)`, `Map.of(...)`, a `HashSet` or random values. If the arguments come from the methods of a class, sort these methods, for example by `Method.toString()`: `Class.getDeclaredMethods()` and `Class.getMethods()` return them in an order that changes from one JVM to another;
* the display name of an invocation must not change from one JVM to another: avoid arguments with an `Object.toString()` that is not overridden, or containing a time, a random value or a `@TempDir` path. Give the invocation a stable name with `@ParameterizedTest(name = "...")`, `@ParameterizedClass(name = "...")` or `Named.of("...", argument)`;
* the dedicated JVM does not get the system properties of the test JVM, such as `user.language` or `user.timezone`: set those that the display names or the conditions (`@EnabledIfSystemProperty`...) depend on with `@JvmOptions("-Dname=value")`.

Otherwise, the test fails with a message starting with `JUnit started <n> tests instead of 1 in the specific JVM where QuickPerf executes` or `In the specific JVM where QuickPerf executes`, which lists the possible causes.

Invocations that depend on the previous ones, such as those of the junit-pioneer `@RetryingTest` retry extension, are not supported with these annotations: only the first attempt exists in the dedicated JVM.

## Parallel execution

QuickPerf supports the JUnit 5 parallel execution (`junit.jupiter.execution.parallel.enabled=true`): each test has its own measures. A test executed in a dedicated JVM, for a [JVM annotation](JVM-annotations), runs there without parallel execution.

SQL executed on other threads, such as the threads of the web server of `@SpringBootTest(webEnvironment = RANDOM_PORT)`, or those of `@Async` and `@Scheduled` methods, is recorded for the tests recording SQL at that time. When several tests record SQL at that time, each of them fails with `Cross-test SQL contamination: QuickPerf cannot reliably attribute the SQL recorded for this test.` Run such a test in isolation, for example with `@Isolated` (JUnit 5.7+), or add a JVM annotation such as `@HeapSize` to execute it in a dedicated JVM. See [SQL annotations](SQL-annotations#sql-executed-on-other-threads-and-parallel-tests).

## JUnit 6

`quick-perf-junit5` also runs on JUnit 6 (Java 17+), with the [JVM annotations](JVM-annotations). With JUnit 6, you can also use `quick-perf-junit6`, which executes the SQL and core annotations in the JVM running JUnit, without starting a dedicated JVM, and does not execute the JVM annotations: see [JUnit 6](JUnit-6).

Register only one of them for a test. Unless QuickPerf is disabled for it, a test registered with both fails with `The QuickPerf JUnit 5 extension (quick-perf-junit5) and the QuickPerf JUnit 6 extension (quick-perf-junit6) are both registered: their SQL recordings would mix.` When both are auto-detected, exclude one of them with `junit.jupiter.extensions.autodetection.exclude`, for example `junit.jupiter.extensions.autodetection.exclude=org.quickperf.junit5.*`.


## Project examples

[JVM & JUnit 5](https://github.com/quick-perf/quickperf-examples/tree/master/jvm-junit5)

[Hibernate & JUnit 5](https://github.com/quick-perf/quickperf-examples/tree/master/hibernate-junit5)

[Spring Boot & JUnit 5](https://github.com/quick-perf/quickperf-examples/tree/master/springboot-junit5)

[Spring Boot 3 & JUnit 5](https://github.com/quick-perf/quickperf-examples/tree/master/springboot3-junit5)

[Spring Boot & JUnit 5 & Testcontainers](https://github.com/quick-perf/quickperf-examples/tree/master/tc-springboot-junit5)

[Micronaut & Hibernate](https://github.com/quick-perf/quickperf-examples/tree/master/micronaut-hibernate-jpa)

[Micronaut Data](https://github.com/quick-perf/quickperf-examples/tree/master/micronaut-data-jdbc)