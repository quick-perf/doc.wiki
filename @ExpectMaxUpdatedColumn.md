With this annotation, the test will fail if an UPDATE statement updates more columns than expected. The annotation checks the number of columns in the SET clause of each UPDATE statement, not the total number of columns updated during the test.

See also the [ExpectUpdatedColumn](./@ExpectUpdatedColumn) annotation.

### :wrench: Elements 
|Name       |Type | Meaning                             | Default value  |
| --------  |:---:|:----------------------------------:|:--------------:|
| value     | int |Maximum number of updated columns   |        0       |

### :mag_right: Example
```java
    @ExpectMaxUpdatedColumn(5)
```