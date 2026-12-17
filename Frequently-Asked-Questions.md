On this page, we gather frequently asked questions.

If you don't find the answer to your question, please explore the documentation for a few minutes. You still don't get your answer? Don't hesitate to [create a question issue](https://github.com/quick-perf/quickperf/issues/new?assignees=&labels=question&template=question.md&title=).


# General

## Why use QuickPerf?
 Explanations [here](Why-use-QuickPerf).

## QuickPerf annotations seem not executed
Check that the test is a [QuickPerf test](QuickPerf-test).

## Global annotations seem not executed
Check that the class implementing `SpecifiableGlobalAnnotations` uses the `org.quickperf` package.

With [JUnit 6](JUnit-6) (`quick-perf-junit6`), the global JVM annotations are never applied: a warning is printed.

Up to QuickPerf 1.1.0, the global annotations were also ignored when the path of the folder containing the class had a `+` sign. Upgrade to QuickPerf 1.2.0.

💡 [What is a global annotation?](QuickPerf#annotation-scopes)

## Are the annotations checked when an assumption aborts the test?
It depends on when the test is aborted, by an assumption (JUnit 4 `Assume`, JUnit 5 and JUnit 6 `Assumptions`) or by a TestNG `SkipException`:
* Before the test method (`@Before`, `@BeforeEach`, `@BeforeMethod`...) or in the test method: QuickPerf checks no annotation, because the test method was not executed, or the abort cut the measurement short. The test is reported as aborted (skipped with JUnit 4 and TestNG).
* After the test method (`@After`, `@AfterEach`): QuickPerf checks the annotations, as for a test that is not aborted. The test fails if a performance-related property is not respected, and is reported as aborted otherwise.

This applies to `QuickPerfJUnitRunner`, `QuickPerfSpringRunner`, `quick-perf-junit5`, `quick-perf-junit6` and `QuickPerfTestNGListener` (`quick-perf-testng`), also when the test is executed in a [dedicated JVM](JVM-annotations#one-jvm-by-test-method). Up to QuickPerf 1.1.0, QuickPerf checked the annotations of an aborted or skipped test on the measurement cut short, and a JUnit 4 test aborted in a dedicated JVM was reported as passed, or as failed without the assumption.

# JVM

## Is a long time spent doing GC?

The fastest way to answer this question with QuickPerf is to use [ProfileJvm annotation](JVM-annotations#profilejvm).
This annotation displays the GC time on the console: 
```
GARBAGE COLLECTION           
Total pause     : 1,264 s   
```
This information can help choose a heap size, for example, with [HeapSize annotation](JVM-annotations#heapsize), to limit GC duration and test length.

## Can I use the JVM annotations with JUnit 6?
Not with `quick-perf-junit6`: it executes every test in the JVM running JUnit, and the JVM annotations need a [dedicated JVM](JVM-annotations#one-jvm-by-test-method). A JVM annotation on a test method or on its class makes the test fail, and the global JVM annotations are ignored with a warning. `quick-perf-junit5` also runs on JUnit 6 and executes the JVM annotations. See [JUnit 6](JUnit-6).

## _org.openjdk.jmc:flightrecorder.rules.jdk_ not found
Up to QuickPerf 1.1.0, `quick-perf-jfr-annotations` depends on version 7 of `org.openjdk.jmc:flightrecorder.rules.jdk`, which is not published on Maven Central. Upgrade to QuickPerf 1.2.0: its `quick-perf-jfr-annotations` depends on version 8.3.1, which is published on Maven Central, and needs a JDK 8+. Your build no longer needs the `https://adoptopenjdk.jfrog.io/adoptopenjdk/jmc-libs` repository.

# SQL

## How to detect N+1 selects
Explanations [here](Easily-detect-and-fix-N-plus-One-SELECT-with-QuickPerf)