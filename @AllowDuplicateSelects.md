Cancels behavior of [@ExpectNoDuplicateSelects](./@ExpectNoDuplicateSelects). It also cancels the deprecated [@DisableSameSelects](./@DisableSameSelects).

Since QuickPerf 1.2.0, this annotation replaces the deprecated [@EnableSameSelects](./@EnableSameSelects).

### :wrench: Elements
|Name     |Type    | Meaning                                                   | Default value  |
| --------|:------:|:----------------------------------------------------------|:--------------:|
| comment | String |To comment on the reason why duplicate selects are allowed |      ""        |

### :mag_right: Example
```java
    @AllowDuplicateSelects(comment = "Reloads the entity to check the update")
    @Test
    public void execute() {
        ...
    }
```
