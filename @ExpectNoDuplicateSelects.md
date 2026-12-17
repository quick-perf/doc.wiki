Verifies that the same SELECT statement is not executed several times with the same parameter values (duplicate selects). If so, the test fails, and the console displays the following message, followed by the executed queries:
```
[PERF] Same SELECT statements
```

Since QuickPerf 1.2.0, this annotation replaces the deprecated [@DisableSameSelects](./@DisableSameSelects), with the same verification. You can disable it on a test class or a test method with [@AllowDuplicateSelects](./@AllowDuplicateSelects).

The same SELECT statement executed with different parameter values does not make the test fail: [@ExpectNoNPlusOneSelects](./@ExpectNoNPlusOneSelects) detects it.

### :mag_right: Example
```java
    @ExpectNoDuplicateSelects
    @Test
    public void execute_same_select_twice() {
        ...
    }
```

With a [global scope](QuickPerf#annotation-scopes), use `SqlAnnotationBuilder.expectNoDuplicateSelects()` in the class implementing `SpecifiableGlobalAnnotations` (in the `org.quickperf` package).
