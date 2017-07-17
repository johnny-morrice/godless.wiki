All data in Godless is a CRDT.  Anything can be joined without conflict.

However, as data is added incrementally, and stored at different physical locations within IPFS, you might not see all the data at once.

However, you can control which data is joined by using a query.  Queries control the CRDT join.

The following query joins all data in the "cars" table:

```
> select cars
```

This queries joins all data in the "Mondeo" row in the cars table:

```
> select cars where str_eq(@key, "Mondeo")
```

By using `where` and `limit` clauses, you constrain the join.

Using `limit`, Godless will exit early without scanning the entire namespace:

```
> select cars limit 10
```

Using `where` will only return full rows found in child namespaces that match your query.  My hope is that this works fine in practise, however, this is definitely something open to discussion and change in order to find the most useful semantics.

The language syntax is intended to be familiar to developers, but at the moment it doesn't do a particularly great job of conveying the subtleties in querying this type of information.  That is something that needs improvement.


