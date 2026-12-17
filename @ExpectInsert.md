Verifies the number of INSERT statements.

See also the [ExpectMaxInsert](./@ExpectMaxInsert) annotation.

⚠️ `@ExpectInsert` can be placed on a test method, not on a test class. For a [global scope](QuickPerf#annotation-scopes), use `SqlAnnotationBuilder.expectInsert(int)`.

### :wrench: Elements 
|Name      |Type | Meaning                   | Default value  |
| -------- |:---:|:-------------------------:|:--------------:|
| value    | int |Number of insert statements|       1        |