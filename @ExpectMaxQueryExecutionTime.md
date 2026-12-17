With this annotation, the test will fail if one request exceeds the max expected query execution time.

If you use a memory database to test the persistence layer, the usage of this annotation does not make sense.

The annotation also works when the test is executed in a [dedicated JVM](JVM-annotations#one-jvm-by-test-method), for example with [@HeapSize](JVM-annotations#heapsize). Before QuickPerf 1.2.0, the query execution times of a test executed in a dedicated JVM were lost: this annotation never made the test fail, and [@AnalyzeSql](./@AnalyzeSql) displayed a longest execution time of 0.

### :wrench: Elements 
|Name                    |Type        | Meaning                                              | Default value  |
| ---------------------- |:----------:|:----------------------------------------------------:|:--------------:|
| thresholdInMilliSeconds| int        |Max allowed query execution time value in milliseconds|       0        |

### :mag_right: Example
```java
    @ExpectMaxQueryExecutionTime(thresholdInMilliSeconds = 2)
    @Test
    public void execute() {
        ...
    }
```
