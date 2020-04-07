
## Statement
A database query.
```
{ Select | Insert | Delete | CreateTable
| Update | CreateType | Drop } ;
```

## Select
***NOT IMPLEMENTED***: SELECT value, AS identifier

***NOT IMPLEMENTED***: where expression is not just an ident

Retrieve rows from a source, such as a table.
```
SELECT { { row | reference | value } [ AS identifier ] [, ...] }  
    [ FROM {table, select, join} ]
    [ WHERE {expression | identifier: pattern} [, ...] ]
```

<!--
Select -> SELECT Comma<Expr> (FROM SelectFrom)? WhereClause?
```

```
SelectFrom -> SelectFrom JoinType SelectFrom2 (ON Expr)?
SelectFrom -> SelectFrom2
```

```
SelectFrom2 -> "(" Select ")"
SelectFrom2 -> Ident
SelectFrom2 -> "(" SelectFrom ")"
```

```
WhereClause -> WHERE Comma<WhereItem>
```

```
WhereItem -> Ident ":" Pattern
WhereItem -> Expr
```

(SELECT a FROM b)
LEFT JOIN
(SELECT b FROM SELECT c FROM SELECT x) ON true
RIGHT JOIN table;
-->

## Join
Combine rows from multiple tables
```
item JoinType item
    [ ON expression ]

where item can be one of:
    identifier
    select
    join
```

## JoinType
***NOT IMPLEMENTED***: Everything except inner joins

```[ LEFT OUT | RIGHT OUTER | FULL OUTER | INNER ] JOIN```



## Expression
***NOT IMPLEMENTED***: identifier.identifier, e.g. table.column

***NOT IMPLEMENTED***: expression AS identifier
```
  { value | identifier | ( expression ) |
    expression operator expression }
```
<!--
```
Expr3 -> Ident
Expr3 -> Value
Expr3 -> "(" Expr ")"
```

```
Expr2 -> Expr2 "=" Expr3
Expr2 -> Expr2 "!=" Expr3
Expr2 -> Expr2 "<=" Expr3
Expr2 -> Expr2 ">=" Expr3
Expr2 -> Expr2 "<" Expr3
Expr2 -> Expr2 ">" Expr3
Expr2 -> Expr3
```

```
Expr1 -> Expr1 AND Expr2
Expr1 -> Expr2
```

```
Expr -> Expr OR Expr1
Expr -> Expr1
```
-->

### Operator
***NOT IMPLEMENTED***: + -
```
{ = | != | < | <= | > | >= | + | - | AND | OR }
```


### Insert
Insert rows into a table.
```
INSERT INTO table [ (column_name [, ...]) ]
    { Select | VALUES { ( expression [, ...] ) [, ...] } }
```

### Delete
***NOT IMPLEMENTED***
<!-- Update -> DELETE FROM Ident WhereClause? -->

Delete rows from a table.
```
DELETE FROM table
    [ WHERE { { Expr | column_name : Pattern } [, ...] } ]
```

### Drop
***NOT IMPLEMENTED***
```
DROP TABLE table
```

### Update
***NOT IMPLEMENTED***
<!-- Update -> UPDATE Ident SET Comma<Ass> WhereClause? -->
Update rows in a table.
```
UPDATE table SET
    { column_name = Expr [, ...] }
    [ WHERE { Expr | column_name : Pattern } [, ...] ]

```


### CreateTable
```
CREATE TABLE table_name ( [ column_name type [, ...] ] )
```

### Value
***NOT IMPLEMENTED***: Strings

***NOT IMPLEMENTED***: Nullable values (or corresponding adt, Option/Maybe)
```
Char | Integer | Double | Bool | Str | VariantValue

where VariantValue is:
    (type::)? variant_name ( [ Value [, ...] ] )
```
