In order to securely program Godless, parametrised queries are provided.

Example usages of the godless/query package:

```
query.Compile("select cars where str_eq(driver, ?)", "Mr Fast")
```

```
query.Compile("select cars where str_eq(??, \"Mr Fast\")", "driver")
```

```
query.Compile("join ?? rows (@key=rowInAnyTable)", "My table")
```