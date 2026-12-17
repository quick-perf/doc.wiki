Add the following dependency:
```xml
 <dependency>
   <groupId>org.quickperf</groupId>
   <artifactId>quick-perf-testng</artifactId>
   <version>1.2.0</version>
   <scope>test</scope>
 </dependency>
```

After that, you can use [core](https://github.com/quick-perf/doc/wiki/Core-annotations) and [JVM](https://github.com/quick-perf/doc/wiki/JVM-annotations) annotations, [*except the JVM profiling annotations*](JVM-annotations#Profile-or-check-your-JVM).

To use the [SQL annotations](SQL-annotations), also add `quick-perf-sql-annotations`, and use a `DataSource` proxied by QuickPerf, built with `QuickPerfSqlDataSourceBuilder.aDataSourceBuilder().buildProxy(dataSource)`, as with [JUnit 4](JUnit-4#sql-annotations).

⚠️ Give every QuickPerf artifact the same version: a QuickPerf 1.2.0 artifact needs the `quick-perf-core` of 1.2.0. With Maven, you can import `quick-perf-bom` and drop the `<version>` lines.

With Spring, `quick-perf-testng` executes no QuickPerf annotation in a test class extending `AbstractTestNGSpringContextTests`. Use `QuickPerfSqlTestNGListener` (`quick-perf-testng-sql-listener`) instead: see [Spring](Spring#testng).

Project examples:
* [JVM & TestNG](https://github.com/quick-perf/quickperf-examples/tree/master/jvm-testng)
* [Hibernate & TestNG](https://github.com/quick-perf/quickperf-examples/tree/master/hibernate-testng)

