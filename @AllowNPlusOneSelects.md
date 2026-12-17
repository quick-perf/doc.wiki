Cancels behavior of [@ExpectNoNPlusOneSelects](./@ExpectNoNPlusOneSelects), for example configured with a [global scope](QuickPerf#annotation-scopes). It also cancels the deprecated [@DisableSameSelectTypesWithDifferentParamValues](./@DisableSameSelectTypesWithDifferentParamValues).

Since QuickPerf 1.2.0, this annotation replaces the deprecated [@EnableSameSelectTypesWithDifferentParamValues](./@EnableSameSelectTypesWithDifferentParamValues).

### :wrench: Elements
|Name     |Type    | Meaning                                              | Default value  |
| --------|:------:|:-----------------------------------------------------|:--------------:|
| comment | String |To comment on the reason why N+1 selects are allowed  |      ""        |

### :mag_right: Example
```java
    @AllowNPlusOneSelects(comment = "Loads at most two teams")
    @Test
    public void execute() {
        ...
    }
```
