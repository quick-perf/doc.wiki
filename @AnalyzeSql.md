The AnalyzeSql annotation builds an analysis report of the SQL executed during the test method execution.

Displayed information is:
- Number of total JDBC executions,
- Longest execution time of all JDBC executions,
- Number of queries for each type (CRUD). Please note that PLSQL like statements will not be counted.
- Alerts and or hints regarding queries syntax (usage of wildcards in select statements, N + 1 one issue etc ... See the [global annotations](./SQL-annotations#configure-global-annotations).
- Sql queries.

This annotation accepts a Writer class (must implement WriterFactory interface) to allow writing to the desired output.
See example below for file export.<p>

```java
   // Helper class used to return a Writer class
   public static class FileWriterBuilder implements WriterFactory {
 
      @Override
      public Writer buildWriter() throws IOException {
          return new FileWriter(desired-path-to-exported-file);
      }
   }
 
   // annotated test method
   @Test
   @AnalyzeSql(writerFactory = FileWriterBuilder.class)
   public void select() {
       ...
   }
```

### :mag_right: Global scope
`SqlAnnotationBuilder.analyzeSql(...)` builds the annotation for a [global scope](QuickPerf#annotation-scopes). Give it `org.quickperf.writer.DefaultWriterFactory.class` to display the report on the console, or your own `WriterFactory` class:
```java
    public Collection<Annotation> specifyAnnotationsAppliedOnEachTest() {
        return Arrays.asList(SqlAnnotationBuilder.analyzeSql(DefaultWriterFactory.class));
    }
```
Before QuickPerf 1.2.0, `SqlAnnotationBuilder.analyzeSql(...)` accepted only `DefaultWriterFactory.class` and failed with a `StackOverflowError`.

Before QuickPerf 1.2.0, with a test executed in a dedicated JVM by a [JVM annotation](JVM-annotations#one-jvm-by-test-method), such as [@HeapSize](JVM-annotations#heapsize), the report showed `MAX TIME: 0 ms`.
