# JUnit 6

`quick-perf-junit6` is the QuickPerf extension for JUnit 6 (JUnit Jupiter 6.0 and later, Java 17 and later). It executes the [SQL annotations](SQL-annotations) and the [core annotations](Core-annotations) in the JVM running JUnit, and never starts a dedicated JVM for a test.

## Setup

Maven Surefire and Failsafe 3.0.0 or later are needed, as for any JUnit 6 project.

`quick-perf-junit6` does not bring JUnit: declare JUnit 6 as usual, for example with `org.junit.jupiter:junit-jupiter`, or with `spring-boot-starter-test` on Spring Boot 4.

### Maven

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.quickperf</groupId>
            <artifactId>quick-perf-bom</artifactId>
            <version>1.2.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>org.quickperf</groupId>
        <artifactId>quick-perf-junit6</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

### Gradle (Kotlin DSL)

```kotlin
dependencies {
    testImplementation(platform("org.quickperf:quick-perf-bom:1.2.0"))
    testImplementation("org.quickperf:quick-perf-junit6")
    testImplementation(platform("org.junit:junit-bom:6.0.3"))
    testImplementation("org.junit.jupiter:junit-jupiter")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher") // Gradle 9 needs it for any JUnit Platform test task
}

tasks.test {
    useJUnitPlatform()
}
```

`quick-perf-junit6` brings `quick-perf-sql-annotations`. Use the BOM: every QuickPerf artifact must have the same version, and `quick-perf-junit6` needs the `quick-perf-core` of its version.

## Prerequisite

The SQL annotations need a `DataSource` proxied by QuickPerf. With Spring Boot 4, add `quick-perf-sql-spring-boot-starter`: it also proxies the `DataSource` of the `@DataJpaTest`, `@JdbcTest`, `@DataJdbcTest` and `@JooqTest` test slices. For the other Spring Boot versions, see [Spring](Spring#spring-boot). With Spring without Spring Boot, see [Spring](Spring#spring-without-spring-boot). Otherwise, use `QuickPerfSqlDataSourceBuilder.aDataSourceBuilder().buildProxy(dataSource)`.

## Registration

Choose one of:

- `@QuickPerfTest` (`org.quickperf.junit6`) on the test class, **declared before the other extension annotations**, such as `@SpringBootTest` or `@DataJpaTest`. It also works on a superclass, and inside a composed annotation.

  ```java
  @QuickPerfTest
  @SpringBootTest
  class PlayerRepositoryTest {

      @Autowired
      private PlayerRepository playerRepository;

      @ExpectSelect(1)
      @Test
      void should_find_the_players_with_one_select() {
          playerRepository.findAll();
      }

  }
  ```

- Autodetection: `junit.jupiter.extensions.autodetection.enabled=true` in `junit-platform.properties`. JUnit then registers the extension before every `@ExtendWith` extension.
- A **`static`** `@RegisterExtension` field. A non-static field misses `beforeAll` and the test constructor. In Kotlin, use `companion object { @JvmField @RegisterExtension val quickPerf = QuickPerfTestExtension() }`.

## What it executes

- The SQL annotations (`@ExpectSelect`, `@ExpectJdbcBatching`, `@DisplaySql`, `@ProfileConnection`...).
- The core annotations: `@MeasureExecutionTime`, `@ExpectMaxExecutionTime`, `@DisableQuickPerf`, `@FunctionalIteration`, `@DebugQuickPerf`, `@DisplayAppliedAnnotations`, `@DisableGlobalAnnotations`.
- Every test is executed in the JVM running JUnit: test methods, `@RepeatedTest`, `@ParameterizedTest`, `@ParameterizedClass`, `@Nested` and dynamic tests. Test classes with the same Spring configuration share their `ApplicationContext`.

## JVM annotations

`@Xms`, `@Xmx`, `@HeapSize`, `@JvmOptions`, `@UseGC`, `@EnableGcLogging`, `@MeasureHeapAllocation`, `@ExpectMaxHeapAllocation`, `@ExpectNoHeapAllocation`, `@MeasureRSS`, `@ExpectMaxRSS`, `@ProfileJvm`, `@ExpectNoJvmIssue` and `@ProfileQuickPerfInTestJvm` need QuickPerf to start a dedicated JVM for the test, so `quick-perf-junit6` never applies them:

- on the test method or its class, the test fails before it runs, with an `ExtensionConfigurationException` (Maven Surefire counts it under "Errors");
- in the global annotations, a warning is printed, and the tests run with the other global annotations.

The QuickPerf extensions for JUnit 4 and JUnit 5, and `QuickPerfTestNGListener` for TestNG, execute the JVM annotations. `quick-perf-junit5` also runs on JUnit 6: you can register it with `org.quickperf.junit5.QuickPerfTest` on the test classes using JVM annotations, and `quick-perf-junit6` with `org.quickperf.junit6.QuickPerfTest` on the others. Do not enable the autodetection then: an auto-detected extension is registered for every test (see [One QuickPerf extension per test](#one-quickperf-extension-per-test)).

## One QuickPerf extension per test

A test registered with both `quick-perf-junit5` and `quick-perf-junit6` fails with a message that says how to keep one, unless QuickPerf is disabled for it. When both are auto-detected, remove `quick-perf-junit5` from the test class path, or exclude it with `junit.jupiter.extensions.autodetection.exclude=org.quickperf.junit5.*`.

## Parallel execution

`quick-perf-junit6` supports the JUnit parallel execution (`junit.jupiter.execution.parallel.enabled=true`): each test has its own measures.

SQL executed on other threads, such as the threads of the web server of `@SpringBootTest(webEnvironment = RANDOM_PORT)`, or those of `@Async` and `@Scheduled` methods, is recorded for the tests recording SQL at that time. When several tests record SQL at that time, each of them fails with `Cross-test SQL contamination: QuickPerf cannot reliably attribute the SQL recorded for this test.` `quick-perf-junit6` cannot isolate a test in a dedicated JVM: run such a test in isolation, for example with `@Isolated`. See [SQL annotations](SQL-annotations#sql-executed-on-other-threads-and-parallel-tests).

## Migration from `quick-perf-junit5`

1. Import the QuickPerf BOM (see [Setup](#setup)), or update its version.
2. Replace the `quick-perf-junit5` dependency with `quick-perf-junit6`.
3. Replace the imports of `org.quickperf.junit5.QuickPerfTest` with `org.quickperf.junit6.QuickPerfTest`, and those of `org.quickperf.junit5.QuickPerfTestExtension`, used with `@ExtendWith` or `@RegisterExtension`, with `org.quickperf.junit6.QuickPerfTestExtension`.
4. Remove the JVM annotations. To keep them, keep `quick-perf-junit5` next to `quick-perf-junit6`, and register it on the test classes using them: see [JVM annotations](#jvm-annotations).

## Known limitations

- The annotations come from the test method and its declaring class only: the annotations of the class enclosing a `@Nested` class do not apply, and an inherited test method gets the class annotations of its superclass.
- With a non-static `@RegisterExtension` field, the SQL of `@BeforeAll` methods and of the test constructor can be attributed to the tests recording at that time.
- An extension registered before QuickPerf that executes the test method itself makes the test fail with an explanation. Micronaut is not tested.
- The `@ProfileConnection` stack traces of Kotlin `suspend` test functions are not cut at the test method.

## Project examples

[Hibernate & JUnit 6](https://github.com/quick-perf/quickperf-examples/tree/master/hibernate-junit6)

[Spring Boot 4 & JUnit 6](https://github.com/quick-perf/quickperf-examples/tree/master/springboot4-junit6)
