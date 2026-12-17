Verifies that SQL statements do not contain a LIKE with a leading wildcard (% or _). If so, the test will fail. 

The annotation checks the patterns written in the SQL statement (`LIKE '%son'`, `LIKE '_on'`, also with the PostgreSQL `ILIKE` operator) and the value of a bind parameter following LIKE (`LIKE ?` executed with `%son`). Since QuickPerf 1.2.0, it also detects a pattern following a tab, a line break, or an opening parenthesis (`LIKE ('%foo')`), and it no longer reports a LIKE written in a SQL comment (`-- LIKE '%foo'`, `/* LIKE '%foo' */`).

⚠️ The values of the bind parameters are checked since QuickPerf 1.2.0. If you upgrade from an earlier version, a test executing a Spring Data JPA derived query such as `findByTitleContaining` or `findByTitleEndingWith` now fails: Spring Data JPA executes it with a `LIKE ?` whose parameter value starts with `%` (`%title%`, `%title`). If this query is acceptable, add [@EnableLikeWithLeadingWildcard](./@EnableLikeWithLeadingWildcard) on the test method.

You can read this [article](https://use-the-index-luke.com/sql/where-clause/searching-for-ranges/like-performance-tuning) explaining why a LIKE with a leading wildcard could be a bad idea for performance.

We recommend configuring _DisableLikeWithLeadingWildcard_ annotation with a [global scope](QuickPerf#annotation-scopes). You can disable the global scope _DisableLikeWithLeadingWildcard_ by adding [_EnableLikeWithLeadingWildcard_](./@EnableLikeWithLeadingWildcard) annotation on specific methods.

### :mag_right: Example
```java
    @DisableLikeWithLeadingWildcard
    @Test
    public void find_books_by_title_suffix() {
        Query nativeQuery = entityManager.createNativeQuery("SELECT * FROM Book b WHERE b.title LIKE ?");
        nativeQuery.setParameter(1, "%foo");
        nativeQuery.getResultList();
    }
```
The test fails with the following message on the console: `[PERF] Like with leading wildcard detected (% or _)`.




