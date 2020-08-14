# General

**QuickPerf annotations are not executed** <details>
Please check that your test is a [QuickPerf test](https://github.com/quick-perf/doc/wiki/QuickPerf-test).
</details>

**_org.openjdk.jmc:flightrecorder.rules.jdk:pom:7.0.0_ not found**
<details>
:point_right: <b>Maven</b>

The error message contains `Failure to find org.openjdk.jmc:flightrecorder.rules.jdk:pom:7.0.0 in`.

Add the `https://adoptopenjdk.jfrog.io/adoptopenjdk/jmc-libs` repository to the POM file:

```xml
<repositories>
        <repository>
            <id>AdoptOpenJDK</id>
            <name>AdoptOpenJDK</name>
            <url>https://adoptopenjdk.jfrog.io/adoptopenjdk/jmc-libs</url>
            <snapshots>
                <enabled>false</enabled>
            </snapshots>
        </repository>
</repositories>
```

:point_right: **Gradle** 

Add the `https://adoptopenjdk.jfrog.io/adoptopenjdk/jmc-libs` repository to the `build.gradle` file:

```XMLX
repositories {
	mavenCentral()
	maven { url 'https://adoptopenjdk.jfrog.io/adoptopenjdk/jmc-libs' }
} 
```
</details>



# JVM

# SQL