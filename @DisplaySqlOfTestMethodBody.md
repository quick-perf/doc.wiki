This annotation  displays on the console the SQL statements produced during the execution of the test method body.

Compared to [DisplaySql](./@DisplaySql) annotation, _DisplaySqlOfTestMethodBody_ does not display the SQL statements of the methods executed before and after the test method body (@Before / @After with JUnit 4, @BeforeEach / @AfterEach with JUnit 5 and JUnit 6, @BeforeClass / @AfterClass, @BeforeAll / @AfterAll). <br>

⚠ *We don't recommend committing this annotation. Indeed, the SQL statements would pollute the logs and may slow down the continuous integration build.*