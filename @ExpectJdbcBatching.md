Verifies that insert, delete, and update statements are processed through JDBC batches of *batchSize* elements.

[JDBC roundtrips can dramatically impact application performance](https://blog.jooq.org/2017/12/18/the-cost-of-jdbc-server-roundtrips/). Batching  of inserts, updates, and deletes statements allow us to reduce the roundtrip number.

You may sometimes think that you are using JDBC batching, but in fact, you are not:  [Article 1](https://abramsm.wordpress.com/2008/04/23/hibernate-batch-processing-why-you-may-not-be-using-it-even-if-you-think-you-are/), [Article 2](https://stackoverflow.com/questions/27697810/hibernate-disabled-insert-batching-when-using-an-identity-identifier).

### :wrench: Elements 
|Name  |Type| Meaning           | Default value  |
| -------- |:---:|:-----------------:|:--------------:|
| batchSize| int |JDBC batch size   |      -1        |

batchSize is optional. With no given batch size value, the annotation checks that insert, delete, and update statements are processed through  JDBC batches without verifying the batch size.

With a batchSize, the JDBC batches have to contain batchSize statements. When there are several batches, the last one can contain fewer statements; a single batch has to contain batchSize statements. Since QuickPerf 1.2.0, an insert, update, or delete executed without JDBC batching after the batches also makes the test fail, for example a native INSERT query executed after a flush of batched inserts:
```
[PERF] Expected batch size <30> but is <0>.
```

Without batchSize, an insert, update, or delete executed without JDBC batching makes the test fail with the `[PERF] JDBC batching is disabled.` message. When Hibernate or Spring Data JPA is on the class path, suggestions to enable JDBC batching follow.

An `executeBatch()` call with no added statement sends nothing to the database: since QuickPerf 1.2.0, the annotation ignores it. Before, it was counted as an execution without JDBC batching.

A 0 batch size means that JDBC batching is disabled.

### :mag_right: Example
```java
    @ExpectJdbcBatching(batchSize = 30)
```
