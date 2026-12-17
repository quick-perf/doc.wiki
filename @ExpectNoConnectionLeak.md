_ExpectNoConnectionLeak_ annotation allows detecting database connection leaks.

The test method will fail if the tested code gets a connection from _javax.sql.DataSource_, with `getConnection()` or `getConnection(String username, String password)`, but does not close it. Before QuickPerf 1.2.0, a leaked connection obtained with a user name and a password was not detected.

The annotation checks the connections obtained by the threads executing the test code. It does not check the connections obtained by other threads, such as an `@Async` or `@Scheduled` task or a web server thread: such a connection can belong to a background job, or to another test executed in parallel. When the test runs in a dedicated JVM, because of a JVM annotation such as [@HeapSize](JVM-annotations#heapsize), the annotation checks the connections obtained by all the threads. See [SQL executed on other threads and parallel tests](SQL-annotations#sql-executed-on-other-threads-and-parallel-tests).

We recommend attributing a [global scope](QuickPerf#annotation-scopes) to this annotation. You can look at the other suggested SQL global scope annotations [here](SQL-annotations#configure-global-annotations).

See also [@ProfileConnection](./@ProfileConnection).

### :mag_right: Example
```java
    @ExpectNoConnectionLeak
    @Test
    public void code_with_connection_leak() throws SQLException {
        Connection connection = getConnection();
        try (PreparedStatement statement = connection.prepareStatement("select isbn from Book");) {
            statement.executeQuery();
        }
    }
```
The test fails with the following message on the console: `[PERF] Database connection leak`.

The test does not fail with this code:
```java
    @ExpectNoConnectionLeak
    @Test
    public void code_without_connection_leak() throws SQLException {
        try (Connection connection = getConnection();
             PreparedStatement statement = connection.prepareStatement("select isbn from Book");) {
            statement.executeQuery();
        }
    }
```