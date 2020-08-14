# General

**QuickPerf annotations are not executed**

 &nbsp; &nbsp; :point_right:  &nbsp;  Please check that your test is a [QuickPerf test](https://github.com/quick-perf/doc/wiki/QuickPerf-test).

<br>

**_org.openjdk.jmc:flightrecorder.rules.jdk:pom:7.0.0_ not found**

 &nbsp; &nbsp; :point_right: &nbsp; Maven, 
`Failure to find org.openjdk.jmc:flightrecorder.rules.jdk:pom:7.0.0 in`

 &nbsp; &nbsp; &nbsp; Add the `https://adoptopenjdk.jfrog.io/adoptopenjdk/jmc-libs` repository to the POM file


 &nbsp; &nbsp; &nbsp;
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

 &nbsp; &nbsp; :point_right: &nbsp; Gradle 
 &nbsp; &nbsp; &nbsp; Add the `https://adoptopenjdk.jfrog.io/adoptopenjdk/jmc-libs` repository to the `build.gradle` file

```XMLX
repositories {
	mavenCentral()
	maven { url 'https://adoptopenjdk.jfrog.io/adoptopenjdk/jmc-libs' }
} 
```




# JVM

# SQL