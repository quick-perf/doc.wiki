# 🚩 Table of contents

[JUnit 4](#junit-4)

[JUnit 5](#junit-5)

[JUnit 6](#junit-6)

[JVM annotations](#JVM-annotations)

[SQL annotations](#SQL-annotations)

[TestNG](#TestNG)

[Project examples](#Project-examples)


# JUnit 4

Add one of the following dependencies below.

**Spring 5**
```xml
<dependency>
  <groupId>org.quickperf</groupId>
  <artifactId>quick-perf-junit4-spring5</artifactId>
  <version>1.2.0</version>
  <scope>test</scope>
</dependency>
```

**Spring 4**
```xml
<dependency>
  <groupId>org.quickperf</groupId>
  <artifactId>quick-perf-junit4-spring4</artifactId>
  <version>1.2.0</version>
  <scope>test</scope>
</dependency>
```

**Spring 3**
```xml
<dependency>
  <groupId>org.quickperf</groupId>
  <artifactId>quick-perf-junit4-spring3</artifactId>
  <version>1.2.0</version>
  <scope>test</scope>
</dependency>
```

⚠️ Give every QuickPerf artifact the same version: a QuickPerf 1.2.0 artifact needs the `quick-perf-core` of 1.2.0. With Maven, you can import `quick-perf-bom` and drop the `<version>` lines.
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
```
The BOM manages every QuickPerf artifact of this page.

**In the test class, use `@RunWith(QuickPerfSpringRunner.class)` instead of `@RunWith(SpringRunner.class)`.**

*QuickPerfSpringRunner* adds QuickPerf features to *SpringRunner* (also called *SpringJUnit4ClassRunner*). <br>

*Java code example with QuickPerfSpringRunner*
```java
	import org.junit.runner.RunWith;
	import org.quickperf.spring.junit4.QuickPerfSpringRunner;

	@RunWith(QuickPerfSpringRunner.class)
	public class AccountTest {

	}
```

**Spring Boot 4.** The `QuickPerfSpringRunner` of `quick-perf-junit4-spring5` relies on `SpringJUnit4ClassRunner`, which Spring Framework 7 deprecates. With Spring Boot 4, prefer [JUnit 6](#junit-6), or [JUnit 5](#junit-5) for the [JVM annotations](#JVM-annotations).

# JUnit 5

First, [add QuickPerf dependencies for JUnit 5](JUnit-5#dependencies).

Second, [transform the test into a QuickPerf test with JUnit 5](JUnit-5#quickperf-test).

# JUnit 6

Add `quick-perf-junit6` and register it, for example with `@QuickPerfTest` (`org.quickperf.junit6`) declared before `@SpringBootTest` or the test slice annotation: see [JUnit 6](JUnit-6).

`quick-perf-junit6` executes the tests in the JVM running JUnit, so the test classes with the same Spring configuration share their `ApplicationContext`. It does not execute the [JVM annotations](#JVM-annotations): for them, use `quick-perf-junit5`, which also runs on JUnit 6.

# JVM annotations

After applying the JUnit 4 or the JUnit 5 configuration above, you can use the [JVM](JVM-annotations) annotations, [*except the JVM profiling annotations*](JVM-annotations#Profile-or-check-your-JVM). To use the last ones, please read [this](JVM-annotations#profile-or-check-your-jvm). `quick-perf-junit6` does not execute the JVM annotations.

_QuickPerf executes annotations after the loading of the SpringContext._ For example, if you use [ProfileJvm](JVM-annotations#Profile-or-check-your-JVM) annotation, QuickPerf will not profile the Spring context loading.


# SQL annotations

QuickPerf needs to intercept the SQL statements sent to the database. 

The sections hereafter describe several ways to allow QuickPerf to intercept the SQL statements with Spring.

⚠️ Give every QuickPerf artifact the same version: a QuickPerf 1.2.0 artifact needs the `quick-perf-core` of 1.2.0. With Maven, you can import [`quick-perf-bom`](#junit-4) and drop the `<version>` lines.

## Spring Boot

With Spring Boot 1, add the following dependency
```xml
<dependency>
  <groupId>org.quickperf</groupId>
  <artifactId>quick-perf-springboot1-sql-starter</artifactId>
  <version>1.2.0</version>
  <scope>test</scope>
</dependency>
```

With Spring Boot 2, add this dependency
```xml
<dependency>
  <groupId>org.quickperf</groupId>
  <artifactId>quick-perf-springboot2-sql-starter</artifactId>
  <version>1.2.0</version>
  <scope>test</scope>
</dependency>
```

With Spring Boot 3 or 4, add this dependency
```xml
<dependency>
  <groupId>org.quickperf</groupId>
  <artifactId>quick-perf-sql-spring-boot-starter</artifactId>
  <version>1.2.0</version>
  <scope>test</scope>
</dependency>
```

The starters of Spring Boot 2, 3 and 4 also proxy the `DataSource` of the `@DataJpaTest`, `@JdbcTest`, `@DataJdbcTest` and `@JooqTest` test slices. The starter of Spring Boot 1 also proxies the `DataSource` of the `@DataJpaTest` and `@JdbcTest` test slices.

The starters of Spring Boot 2 and of Spring Boot 3 and 4 are not interchangeable: `quick-perf-springboot2-sql-starter` does nothing with Spring Boot 3 and 4, and `quick-perf-sql-spring-boot-starter` does not support Spring Boot 2. When you upgrade from Spring Boot 2 to Spring Boot 3, replace the first with the second.

If a test fails while QuickPerf has intercepted no SQL execution, the failure message says what to add. For example, with Spring Boot 3 or 4 and without the starter:
```
No SQL execution is detected.
QuickPerf uses a proxy on the data source to intercept the SQL executions.

To configure it, add the following dependency:
	* Maven
		<dependency>
			<groupId>org.quickperf</groupId>
			<artifactId>quick-perf-sql-spring-boot-starter</artifactId>
			<scope>test</scope>
		</dependency>
	* Gradle
		testImplementation("org.quickperf:quick-perf-sql-spring-boot-starter")
	* Other: https://search.maven.org/search?q=a:quick-perf-sql-spring-boot-starter
```

With `quick-perf-springboot2-sql-starter` on Spring Boot 3 or 4, the failure message asks to replace it with `quick-perf-sql-spring-boot-starter`.

### Known limitations

- No GraalVM native support. In native tests (`mvn -PnativeTest test`, or Gradle `nativeTest`), the Spring test contexts with a `DataSource` are expected to fail to start, including those of the tests without QuickPerf annotations: `quick-perf-sql-spring-boot-starter` wraps the `DataSource` in a class-based proxy generated at runtime, which Spring 6 and later refuse in a native image.

## Spring without Spring Boot

With Spring 4 add
```xml
<dependency>
  <groupId>org.quickperf</groupId>
  <artifactId>quick-perf-sql-spring4</artifactId>
  <version>1.2.0</version>
  <scope>test</scope>
</dependency>
```

With Spring 5, 6 or 7 add
```xml
<dependency>
  <groupId>org.quickperf</groupId>
  <artifactId>quick-perf-sql-spring5</artifactId>
  <version>1.2.0</version>
  <scope>test</scope>
</dependency>
```

Then add the `org.quickperf.spring.sql.QuickPerfSqlConfig` configuration to the configuration classes of the test context. Without Spring Boot, `@Import` on a test class has no effect: put `@Import(QuickPerfSqlConfig.class)` on a `@Configuration` class of the test context instead.

With Spring 3, `quick-perf-junit4-spring3` contains `org.quickperf.spring.sql.QuickPerfProxyBeanPostProcessor`, but no `QuickPerfSqlConfig`: declare the bean post-processor with a static `@Bean` method (see [Java configuration](#java-configuration)) or in XML (see [XML configuration](#xml-configuration)).

### :mag_right: Examples

With JUnit 5 (`@QuickPerfTest` of `org.quickperf.junit5`) and Spring 5 or later, or with JUnit 6 (`@QuickPerfTest` of `org.quickperf.junit6`) and Spring 7:
```java
import org.quickperf.junit6.QuickPerfTest; // org.quickperf.junit5.QuickPerfTest with JUnit 5
import org.quickperf.spring.sql.QuickPerfSqlConfig;
import org.springframework.test.context.junit.jupiter.SpringJUnitConfig;

@QuickPerfTest
@SpringJUnitConfig({AppConfig.class, QuickPerfSqlConfig.class})
class PlayerRepositoryTest {

}
```

With JUnit 4:
```java
import org.junit.runner.RunWith;
import org.quickperf.spring.junit4.QuickPerfSpringRunner;
import org.quickperf.spring.sql.QuickPerfSqlConfig;
import org.springframework.test.context.ContextConfiguration;

@RunWith(QuickPerfSpringRunner.class)
@ContextConfiguration(classes = {AppConfig.class, QuickPerfSqlConfig.class})
public class PlayerRepositoryTest {

}
```

## REST controller without MockMvc

With `webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT` or `DEFINED_PORT`, the web server executes the SQL statements on its own threads. QuickPerf records them for the test recording SQL at that time: the test does not need a dedicated JVM.

Do not execute these tests in parallel with other tests:
- When several QuickPerf tests record SQL at the same time, QuickPerf cannot tell which one caused the statements of the server threads, and fails each of them with a cross-test contamination error.
- The statements caused at the same time by a test that records no SQL, such as a test not executed by QuickPerf or a test without SQL annotations, are counted for the recording test, without error.

With `quick-perf-junit5` or `QuickPerfSpringRunner`, a JVM annotation such as `@HeapSize` executes the test in a dedicated JVM, which isolates it. `quick-perf-junit6` and `QuickPerfSqlTestNGListener` never execute a test in a dedicated JVM.

:point_right: &nbsp;[SQL executed on other threads and parallel tests](SQL-annotations#sql-executed-on-other-threads-and-parallel-tests)

### :mag_right: Example with Spring Boot 3.2 or later

The test calls the controller with the `RestClient` of Spring Framework 6.1 and later.
```java
import football.FootballApplication;
import football.dto.PlayerWithTeamName;
import org.junit.jupiter.api.Test;
import org.quickperf.junit6.QuickPerfTest; // org.quickperf.junit5.QuickPerfTest with JUnit 5
import org.quickperf.sql.annotation.ExpectSelect;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.server.LocalServerPort;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.client.RestClient;

import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;

@QuickPerfTest
@SpringBootTest(classes = {FootballApplication.class}
              , webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT
               )
class PlayerControllerTest {

    @LocalServerPort
    private int port;

    private final RestClient restClient = RestClient.create();

    @ExpectSelect(1)
    @Test
    void should_get_all_players() {

        // GIVEN
        String url = "http://localhost:" + port + "/players";

        // WHEN
        ParameterizedTypeReference<List<PlayerWithTeamName>> paramType = new ParameterizedTypeReference<>() {};
        ResponseEntity<List<PlayerWithTeamName>> playersResponseEntity = restClient
                .get().uri(url)
                .retrieve()
                .toEntity(paramType);

        // THEN
        assertThat(playersResponseEntity.getStatusCode()).isEqualTo(HttpStatus.OK);

        List<PlayerWithTeamName> players = playersResponseEntity.getBody();
        assertThat(players).hasSize(2);

    }

}
```

### :mag_right: Example with Spring Boot 2 and JUnit 4
```java
import football.FootballApplication;
import football.dto.PlayerWithTeamName;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.quickperf.spring.junit4.QuickPerfSpringRunner;
import org.quickperf.sql.annotation.ExpectSelect;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.client.TestRestTemplate;
import org.springframework.boot.web.server.LocalServerPort;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.http.HttpMethod;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;

import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;

@RunWith(QuickPerfSpringRunner.class)
@SpringBootTest(classes = {FootballApplication.class}
              , webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT
               )
public class PlayerControllerTest {

    @LocalServerPort
    private int port;

    @Autowired
    private TestRestTemplate restTemplate;

    @ExpectSelect(1)
    @Test
    public void should_get_all_players() {

        // GIVEN
        String url = "http://localhost:" + port + "/players";

        // WHEN
        ParameterizedTypeReference<List<PlayerWithTeamName>> paramType = new ParameterizedTypeReference<List<PlayerWithTeamName>>() {};
        ResponseEntity<List<PlayerWithTeamName>> playersResponseEntity = restTemplate
                .exchange(url, HttpMethod.GET, null, paramType);

        // THEN
        assertThat(playersResponseEntity.getStatusCode()).isEqualTo(HttpStatus.OK);

        List<PlayerWithTeamName> players = playersResponseEntity.getBody();
        assertThat(players).hasSize(2);

    }

}
```

## Java configuration

To declare the bean post-processor yourself instead of using `QuickPerfSqlConfig`, use a **static** `@Bean` method whose declared return type is `QuickPerfProxyBeanPostProcessor`:
```java
import org.quickperf.spring.sql.QuickPerfProxyBeanPostProcessor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class TestDataSourceConfig {

    @Bean
    public static QuickPerfProxyBeanPostProcessor quickPerfProxyBeanPostProcessor() {
        return new QuickPerfProxyBeanPostProcessor();
    }

}
```

⚠️ With a non-static `@Bean` method, Spring creates the declaring `@Configuration` class before it registers the bean post-processors that handle `@Autowired`, `@Value` and `@PostConstruct`. These annotations are then ignored in that class, and constructor injection fails.

`QuickPerfProxyBeanPostProcessor` implements `PriorityOrdered`: Spring registers it before the `Ordered` bean post-processors, so it also proxies a `DataSource` that one of them depends on. Spring looks for `PriorityOrdered` on the declared return type of the `@Bean` method: declare `QuickPerfProxyBeanPostProcessor`, not `BeanPostProcessor`.

## XML configuration

```xml
<bean id="QuickPerfProxyBeanPostProcessor" class = "org.quickperf.spring.sql.QuickPerfProxyBeanPostProcessor" />
```

## DataSource beans delegating to other DataSources

QuickPerf records each query once, even when it goes through several `DataSource`s proxied by QuickPerf. This covers a `DataSource` bean that delegates to another `DataSource` bean (for example a `DelegatingDataSource` or a `LazyConnectionDataSourceProxy`, including its read-only `DataSource`), a routing `DataSource` whose targets are `DataSource` beans, and a `DataSource` bean built with `QuickPerfSqlDataSourceBuilder` while a starter or `QuickPerfProxyBeanPostProcessor` is also used. Before QuickPerf 1.2.0, these queries could be counted twice.

If your build manages the version of `net.ttddyy:datasource-proxy`, use 1.10 or later: QuickPerf depends on 1.11.2. With an older version, QuickPerf does not detect a QuickPerf proxy nested in another one, such as the proxy of a routing `DataSource` around the proxies of its targets, and counts their queries twice.

## Exceptions of the DataSource

A `DataSource` bean proxied by a QuickPerf starter or by `QuickPerfProxyBeanPostProcessor` throws the exceptions of the original `DataSource`, for example the `SQLException` of `getConnection()` when the database refuses the connection. Before QuickPerf 1.2.0, they were wrapped in an `UndeclaredThrowableException`, whose cause was an `InvocationTargetException`.

# TestNG

`QuickPerfSqlTestNGListener` executes the [SQL annotations](SQL-annotations) and the [core annotations](Core-annotations) of TestNG tests using Spring. Add it:
```xml
<dependency>
  <groupId>org.quickperf</groupId>
  <artifactId>quick-perf-testng-sql-listener</artifactId>
  <version>1.2.0</version>
  <scope>test</scope>
</dependency>
```

Its version must match the version of your other QuickPerf artifacts. With Maven, you can import [`quick-perf-bom`](#junit-4) and drop the `<version>` line.

The SQL annotations also need a `DataSource` proxied by QuickPerf: see [SQL annotations](#SQL-annotations). `quick-perf-sql-spring-boot-starter`, `quick-perf-springboot2-sql-starter`, `quick-perf-sql-spring4` and `quick-perf-sql-spring5` bring `quick-perf-sql-annotations`.

Declare the listener with `@Listeners(QuickPerfSqlTestNGListener.class)` on each test class using QuickPerf annotations, or on a superclass they share. The test classes extend `AbstractTestNGSpringContextTests`. TestNG applies a listener declared this way to every test class of the suite, but a test class executed alone, from an IDE for example, has it only if it declares or inherits it. To register it for every TestNG run instead, add a `src/test/resources/META-INF/services/org.testng.ITestNGListener` file containing `org.quickperf.testng.QuickPerfSqlTestNGListener`.

### :mag_right: Example
```java
import org.quickperf.sql.annotation.ExpectSelect;
import org.quickperf.testng.QuickPerfSqlTestNGListener;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.testng.AbstractTestNGSpringContextTests;
import org.testng.annotations.Listeners;
import org.testng.annotations.Test;

@SpringBootTest
@Listeners(QuickPerfSqlTestNGListener.class)
public class PlayerServiceTest extends AbstractTestNGSpringContextTests {

    @Autowired
    private PlayerService playerService;

    @ExpectSelect(1)
    @Test
    public void should_find_all_players_with_team_name() {
        playerService.findPlayersWithTeamName();
    }

}
```

`QuickPerfSqlTestNGListener` executes the tests in the JVM running TestNG. It does not support the [JVM annotations](#JVM-annotations), which need a dedicated JVM, and it does not reject them: when another QuickPerf artifact brings them to the test class path, they are not applied as expected, and no message says so.

`quick-perf-testng` does not execute them either: its `QuickPerfTestNGListener` executes no QuickPerf annotation for a test class extending `AbstractTestNGSpringContextTests`. Do not use `quick-perf-testng` and `QuickPerfSqlTestNGListener` in the same TestNG run: `quick-perf-testng` registers `QuickPerfTestNGListener` for every run, and both listeners would execute the annotations of the other test classes.

### Known limitations

- Do not execute the tests in parallel: the listener keeps the state of one test at a time.
- The listener also checks the configuration methods, against the global annotations and the annotations of the class declaring each method. So the annotations of a test class apply to its own `@BeforeMethod` methods, and the global annotations to the configuration methods of `AbstractTestNGSpringContextTests`: for example, a global `@ExpectMaxExecutionTime` fails its `@BeforeClass` method that loads the `ApplicationContext` when the context starts slowly.
- A test that throws the exception declared in its `expectedExceptions` is reported as failed. This also happens in the test classes of the suite that do not declare the listener.
 
# Project examples

[Spring Boot & Junit4](https://github.com/quick-perf/quickperf-examples/tree/master/springboot-junit4)

[Spring Boot & Junit5](https://github.com/quick-perf/quickperf-examples/tree/master/springboot-junit5)

[Spring Boot 3 & JUnit 5](https://github.com/quick-perf/quickperf-examples/tree/master/springboot3-junit5)

[Spring Boot 4 & JUnit 6](https://github.com/quick-perf/quickperf-examples/tree/master/springboot4-junit6)

[Spring Boot & Junit5 & Testcontainers](https://github.com/quick-perf/quickperf-examples/tree/master/tc-springboot-junit5)
