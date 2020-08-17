<div align="center">
<img src="https://pbs.twimg.com/profile_banners/926219963333038086/1518645789" alt="QuickPerf"/>
</div><br>

>***QuickPerf is a testing library for Java to quickly evaluate and improve some performance properties.***

---
<p align="center">
  <a href="https://search.maven.org/search?q=org.quickperf">
    <img src="https://maven-badges.herokuapp.com/maven-central/org.quickperf/quick-perf/badge.svg"
         alt="Maven Central">
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/quick-perf/quickperf/blob/master/LICENSE.txt">
    <img src="https://img.shields.io/badge/license-Apache2-blue.svg"
         alt = "License">
  </a>
  &nbsp;&nbsp;
  <a href="https://twitter.com/quickperf">
      <img src="https://img.shields.io/twitter/follow/QuickPerf.svg?label=Follow%20%40QuickPerf&style=social"
           alt = "Twitter Follow">
  </a> 
  &nbsp;&nbsp;
  <a href="https://gitter.im/quickperf">
     <img src="https://img.shields.io/gitter/room/quick-perf/quickperf?color=orange"
          alt = "Gitter">
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/quick-perf/quickperf">
  :octocat:
  </a>
 &nbsp;&nbsp;
  <a href="https://www.youtube.com/playlist?list=PLyRtZQwOxA6ekhEr2H2nNV42ZLD8OkPEx">
:tv:
  </a>   
<p align="center">

---

**QuickPerf works with JUnit 4, JUnit 5, TestNG and a JDK 1.7+.** <br>


## Execute QuickPerf

<table>
 <tr>
    <td><h3><a href="https://github.com/quick-perf/doc/wiki/JUnit-4">JUnit 4</a></h3></td>
    <td><h3><a href="https://github.com/quick-perf/doc/wiki/JUnit-5">JUnit 5</a></h3></td>
    <td><h3><a href="https://github.com/quick-perf/doc/wiki/TestNG">TestNG</a></h3></td>
    <td><h3><a href="https://github.com/quick-perf/doc/wiki/Have-clickable-links-in-your-IDE">Have clickable links in your IDE</a></h3></td>
 </tr>
 <tr>
    <td><h3><a href="https://github.com/quick-perf/doc/wiki/Spring">Spring</a></h3></td>
    <td><h3><a href="https://github.com/quick-perf/quickperf-examples#micronaut">Micronaut (preview)</a></h3></td>
    <td><h3><a href="https://github.com/quick-perf/quickperf-examples#quarkus">Quarkus (preview)</a></h3></td>
 </tr>
 <tr>
    </tr>
</table>

## Use QuickPerf features
### Annotation scopes
An annotation can have three scopes: **global**, **class**, **method**
<details>
<summary>Scope definitions</summary>

* **Global scope** <br>
The annotation applies on each [QuickPerf test](https://github.com/quick-perf/doc/wiki/QuickPerf-test).<br>
To configure global scope annotations, create a class implementing `SpecifiableGlobalAnnotations` interface in an `org.quickperf` package.  <br>
`CoreAnnotationBuilder`, `SqlAnnotationBuilder`, and `JvmAnnotationBuilder`are available to help to build global scope annotations.
* **Class scope** <br>
The annotation is on the test class. It overrides the configuration of the same annotation with global scope.
* **Test method scope** <br>
The annotation is on the test method. It overrides the configuration of the same annotation with test class and global scopes.

</details>
<br/>

💡 **[Examples illustrating how annotation scopes work](https://github.com/quick-perf/doc/wiki/Example-illustrating-how-annotation-scopes-work)**

### Annotations

<table>
 <tr>
    <td><h3><a href="https://github.com/quick-perf/doc/wiki/JVM-annotations">JVM</a></h3> Heap allocation, profiling, ...</td>
    <td><h3><a href="https://github.com/quick-perf/doc/wiki/JVM-annotations">SQL</a></h3> <a href="https://github.com/quick-perf/doc/wiki/Easily-detect-and-fix-N-plus-One-SELECT-with-QuickPerf"><bold>Easily <bold>detect N+1 select</bold></a>, JDBC batching disabled, ...</td>
    <td><h3><a href="https://github.com/quick-perf/doc/wiki/core-annotations">Core</a></h3> Execution time, debugging, ...</td>
 </tr>
</table>

## How to
:point_right: &nbsp;Disable QuickPerf

<details>

To disable QuickPerf features you can pass *-DdisableQuickPerf=true* to your JVM or use [some core annotations](https://github.com/quick-perf/doc/wiki/core-annotations) (@DisableQuickPerf, @FunctionalIteration, 
@DisableGlobalAnnotations).

</details>
 
:point_right: &nbsp;[Detect and fix N+1 select](https://github.com/quick-perf/doc/wiki/Easily-detect-and-fix-N-plus-One-SELECT-with-QuickPerf)

## Frequently Asked questions

The answer to your question may be [here](https://github.com/quick-perf/doc/wiki/Frequently-Asked-Questions).

## Project examples
[Maven performance](https://github.com/quick-perf/maven-test-bench)<br><br>
[QuickPerf examples (*JUnit 4*, *JUnit 5*, *TestNG*, *Hibernate*, *Spring*, *Spring Boot*, *Micronaut*, *Quarkus*, *...*)](https://github.com/quick-perf/quickperf-examples)