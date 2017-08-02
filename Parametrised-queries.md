In order to securely program Godless, parametrised queries are provided.

Example usages:

```
query, err := query.Compile("select cars where str_eq(driver, ?)", "Mr Fast")
```

```
query, err := query.Compile("select cars where str_eq(??, \"Mr Fast\")", "driver")
```

```
query, err := query.Compile("join ?? rows (@key=rowInAnyTable)", "My table")
```