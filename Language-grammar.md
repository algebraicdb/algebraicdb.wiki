
## Statement
A database query.
```
{ Select | Insert | Delete | CreateTable
| Update | CreateType | Drop } ;
```

## Select
***NOT IMPLEMENTED***: SELECT value AS identifier

***NOT IMPLEMENTED***: SELECT Expr (where Expr is not just an ident)

***NOT IMPLEMENTED***: SELECT *

Retrieve rows from a source, such as a table.
<pre>
SELECT [ * | Expression [ AS <b>identifier</b> ] [, ...] ]  
    [ FROM { <b>table</b>, Select, Join } ]
    [ WHERE { Expression | <b>identifier</b>: Pattern } [, ...] ]
</pre>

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
<pre>
<b>item</b> JoinType <b>item</b>
    [ ON Expression ]

where <b>item</b> can be one of:
    <b>identifier</b>
    Select
    Join
</pre>

## JoinType
***NOT IMPLEMENTED***: Everything except inner joins

```[ LEFT OUT | RIGHT OUTER | FULL OUTER | INNER ] JOIN```



## Pattern
Destructure a value (for example in a WHERE clause).
<pre>
_ | <b>identifier</b> | PrimitiveValue |
[ <b>type</b> :: ] <b>variant_name</b> ( [ Pattern [, ...] ] )

where PrimitiveValue is:
    Char | Integer | Bool | Double
</pre>


## Expression
***NOT IMPLEMENTED***: identifier.identifier, e.g. table.column

***NOT IMPLEMENTED***: Expression AS identifier
<pre>
{ <b>identifier</b> | Value | ( Expression ) | Expression Operator Expression }
</pre>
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

## Operator
***NOT IMPLEMENTED***: + -
```
{ = | != | < | <= | > | >= | + | - | AND | OR }
```


## Insert
Insert rows into a table.
<pre>
INSERT INTO <b>table</b> [ (<b>column_name</b> [, ...]) ]
    { Select | VALUES { ( Expression [, ...] ) [, ...] } }
</pre>

## Delete
***NOT IMPLEMENTED***
<!-- Update -> DELETE FROM Ident WhereClause? -->
<pre>
DELETE FROM <b>table</b>
    [ WHERE { { Expr | <b>column_name</b> : Pattern } [, ...] } ]
</pre>

## Drop
<pre>
DROP TABLE <b>table</b>
</pre>

## Update
***NOT IMPLEMENTED***
<!-- Update -> UPDATE Ident SET Comma<Ass> WhereClause? -->
Update rows in a table.
<pre>
UPDATE <b>table</b> SET
    { <b>column_name</b> = Expr [, ...] }
    [ WHERE { Expr | <b>column_name</b> : Pattern } [, ...] ]
</pre>

## CreateType
<!--
CreateType: CreateType<'input> = {
    CREATE TYPE
        <name:Spanned<Ident>>
        AS VARIANT
        "{" <variants:Comma<VarDef>> "}"
        => CreateType::Variant {
            name, variants
        },
}
-->
<pre>
CREATE TYPE <b>name</b> AS VARIANT { [ VarDef [, ...] ] }

where VarDef is:
    <b>variant_name</b> ( [ type [, ...] ] )
</pre>

## CreateTable
<pre>
CREATE TABLE <b>table_name</b> ( [ <b>column_name</b> <b>type</b> [, ...] ] )
</pre>

## Value
***NOT IMPLEMENTED***: Strings

***NOT IMPLEMENTED***: Nullable values (or corresponding adt, Option/Maybe)
<pre>
Char | Integer | Double | Bool | String | VariantValue

where VariantValue is:
    [ <b>type</b> :: ] <b>variant_name</b> ( [ Value [, ...] ] )
</pre>
