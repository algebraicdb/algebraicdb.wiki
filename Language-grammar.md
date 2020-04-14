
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
<pre><code>
SELECT { { Expression } [ AS <b>identifier</b> ] [, ...] }  
    [ FROM { <b>table</b>, Select, Join} ]
    [ WHERE { Expression | <b>identifier</b>: Pattern } [, ...] ]
</code></pre>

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
<pre><code>
<b>item</b> JoinType <b>item</b>
    [ ON Expression ]

where <b>item</b> can be one of:
    <b>identifier</b>
    Select
    Join
</code></pre>

## JoinType
***NOT IMPLEMENTED***: Everything except inner joins

```[ LEFT OUT | RIGHT OUTER | FULL OUTER | INNER ] JOIN```



## Expression
***NOT IMPLEMENTED***: identifier.identifier, e.g. table.column

***NOT IMPLEMENTED***: Expression AS identifier
<code><pre>
  { <b>identifier</b> | Value | ( Expression ) | Expression Operator Expression }
</code></pre>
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
<code><pre>
INSERT INTO <b>table</b> [ (<b>column_name</b> [, ...]) ]
    { Select | VALUES { ( Expression [, ...] ) [, ...] } }
</code></pre>

### Delete
***NOT IMPLEMENTED***
<!-- Update -> DELETE FROM Ident WhereClause? -->

<code><pre>
DELETE FROM <b>table</b>
    [ WHERE { { Expr | <b>column_name</b> : Pattern } [, ...] } ]
</code></pre>

### Drop
***NOT IMPLEMENTED***
<code><pre>
DROP TABLE <b>table</b>
</code></pre>

### Update
***NOT IMPLEMENTED***
<!-- Update -> UPDATE Ident SET Comma<Ass> WhereClause? -->
Update rows in a table.
<code><pre>
UPDATE <b>table</b> SET
    { <b>column_name</b> = Expr [, ...] }
    [ WHERE { Expr | <b>column_name</b> : Pattern } [, ...] ]
</code></pre>


### CreateTable
<code><pre>
CREATE TABLE <b>table_name</b> ( [ <b>column_name</b> <b>type</b> [, ...] ] )
</code></pre>

### Value
***NOT IMPLEMENTED***: Strings

***NOT IMPLEMENTED***: Nullable values (or corresponding adt, Option/Maybe)
<code><pre>
Char | Integer | Double | Bool | String | VariantValue

where VariantValue is:
    (<b>type</b>::)? <b>variant_name</b> ( [ Value [, ...] ] )
</code></pre>
