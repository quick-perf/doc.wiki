## What is a QuickPerf test?

A _QuickPerf test_ executes QuickPerf annotations.

## How to create a QuickPerf test?

* **JUnit 4:** Add `@RunWith(QuickPerfJUnitRunner.class)` on the test class

* **JUnit 4 + Spring:** Replace `@RunWith(SpringRunner.class)` by `@RunWith(QuickPerfSpringRunner.class)`

* **JUnit 5:** [Enable JUnit 5 automatic extension registration](JUnit-5#automatically-register-quickperf-extension) or add `@QuickPerfTest` (`org.quickperf.junit5.QuickPerfTest`) on the test classes

* **JUnit 6:** [Enable the automatic extension registration](JUnit-6#registration) or add `@QuickPerfTest` (`org.quickperf.junit6.QuickPerfTest`) on the test classes, before the other extension annotations

* **TestNG:** No annotation to add

* **TestNG + Spring:** Add `@Listeners(QuickPerfSqlTestNGListener.class)` (`quick-perf-testng-sql-listener`) on the test classes: see [Spring](Spring#testng)