Here follows a list of all the most representative commands that will help you write complex queries. This list intends
to be a repository of the expected behaviour of the query class. Feel free to mix these examples, whenever possible and
allowed, to get what you want.

Note that all code snippets provided are correct and valid although they will not have much value as a final SQL string.
Here we are emphasizing the SQL strings returned by the Query class to demonstrate how its methods process inputs and
how they should be used.
For a better explanation of building real complex SQL strings, take a look on the
page [Complex Queries](complex-queries).

## 1. Delete From Statement

### 1.1. With Schema and Table

Code Snippet:

~~~c#
string raw = new Query().DeleteFrom("schema", "table").ToSql();
~~~

SQL string Output:

~~~sql
DELETE FROM [schema].[table]
~~~

### 1.2. With Table Only

Code Snippet:

~~~c#
string raw = new Query().DeleteFrom("table").ToSql();
~~~

SQL string Output:

~~~sql
DELETE FROM [table]
~~~

## 2. From Clause

### 2.1. With Table Only

Code Snippet:

~~~c#
string result = new Query().From("table").ToSql();
~~~

SQL string Output:

~~~sql
 FROM [table]
~~~

### 2.2. With Table And Schema

Code Snippet:

~~~c#
string result = new Query().From("schema", "table").ToSql();
~~~

SQL string Output:

~~~sql
 FROM [schema].[table]
~~~

## 3. Group By Clause

### 3.1. With Columns

Code Snippets:

~~~c#
string[] columns = { "col1", "col2", "col3" }; 

string result = new Query().GroupBy(columns).ToSql();
~~~

Or

~~~c#
string result = new Query().GroupBy("col1", "col2", "col3").ToSql();
~~~

SQL string Output:

~~~sql
 GROUP BY [col1], [col2] [col3]
~~~

## 4. Having Clause

### 4.1. With Condition Object

Code Snippets:

~~~c#
var conditions = new Condition()
    .GreaterEqual(Aggregator.Max("col1"), 1).And
    .Differs(Aggregator.Sum("col2"), 2);
    
string result = new Query().Having(condition).ToSql();
~~~

SQL string Output:

~~~sql
 HAVING (MAX([col1]) >= 1 AND SUM([col2]) != 2)
~~~

### 4.2. With Condition Lambda

Code Snippets:

~~~c#
string result = new Query().Having(cond => cond
    .GreaterEqual(Aggregator.Max("col1"), 1).And
    .Differs(Aggregator.Sum("col2"), 2)
).ToSql();
~~~

SQL string Output:

~~~sql
 HAVING (MAX([col1]) >= 1 AND SUM([col2]) != 2)
~~~

## 5. Insert Statement

### 5.1. With Table Only

Code Snippets:

~~~c#
string result = new Query().InsertInto("table").ToSql();
~~~

SQL string Output:

~~~sql
INSERT INTO [table]
~~~

### 5.2. With Table and Columns

Code Snippets:

~~~c#
string[] columns = { "col1", "col2", "col3" };
string result = new Query().InsertInto("table", columns).ToSql();
~~~

SQL string Output:

~~~sql
INSERT INTO [table] ([col1], [col2], [col3])
~~~

### 5.3. With Schema and Table

Code Snippets:

~~~c#
string result = new Query().InsertInto("schema", "table").ToSql();
~~~

SQL string Output:

~~~sql
INSERT INTO [schema].[table]
~~~

### 5.4. With Schema, Table and Columns

Code Snippets:

~~~c#
string[] columns = { "col1", "col2", "col3" };
string result = new Query().InsertInto("schema", "table", columns).ToSql();
~~~

SQL string Output:

~~~sql
INSERT INTO [schema].[table] ([col1], [col2], [col3])
~~~

## 6. Into Clause

### 6.1. With Table Only

Code Snippets:

~~~c#
string result = new Query().Into("table").ToSql();
~~~

SQL string Output:

~~~sql
INTO [table]
~~~

### 6.2. With Schema and Table

Code Snippets:

~~~c#
string result = new Query().Into("schema", "table").ToSql();
~~~

SQL string Output:

~~~sql
INTO [schema].[table]
~~~

### 6.3. With Table and External Database

Code Snippets:

~~~c#
string result = new Query().IntoIn("schema", "table", "externalDb").ToSql();
~~~

SQL string Output:

~~~sql
INTO [schema].[table] IN 'externalDb'
~~~

### 6.4. With Table and External Database

Code Snippets:

~~~c#
string result = new Query().IntoIn("table", "externalDb").ToSql();
~~~

SQL string Output:

~~~sql
INTO [table] IN 'externalDb'
~~~

## 7. Join Clause

Here we present only examples for `INNER JOIN` for brevity's sake.
But we also provide methods for `CROSS JOIN`, `OUTER JOIN`, `LEFT JOIN` and `RIGHT JOIN` in the library.
You just have to change the name of the method in the snippets below.

### 7.1. With Table Only

Code Snippets:

~~~c#
string result = new Query().InnerJoin("table").ToSql();
~~~

SQL string Output:

~~~sql
 INNER JOIN [table]
~~~

### 7.2. With Table and Schema

Code Snippets:

~~~c#
string result = new Query().InnerJoin("schema", "table").ToSql();
~~~

SQL string Output:

~~~sql
 INNER JOIN [schema].[table]
~~~

## 8. On Clause

### 8.1. With Left and Right Tables and Keys

Code Snippets:

~~~c#
string result = new Query().On("table1","key1", "table2","key2").ToSql();
~~~

SQL string Output:

~~~sql
 ON [table1].[key1] = [table2].[key2]
~~~

### 8.2. With Tables, Keys and Additional Conditions

Code Snippets:

~~~c#
var conditions = new Condition().Equals("col1", 1).And.IsNull("col2");

string result = new Query().On("table1", "key1", "table2", "key2", Connective.And, conditions).ToSql();
~~~

SQL string Output:

~~~sql
ON [table1].[key1] = [table2].[key2] AND ([col1] = 1) AND ([col2] IS NULL)
~~~

## 9. Order By Clause

### 9.1. With Columns

Code Snippet:

~~~c#
string[] columns = { "col1", "col2", "col3" };

string result = new Query().OrderBy(columns).ToSql();
~~~

Or

~~~c#
string result = new Query().OrderBy("col1", "col2", "col3").ToSql();
~~~

SQL string Output:

~~~sql
 ORDER BY [col1], [col2], [col3]
~~~

## 10. Select Statement

### 10.1. All columns

Code Snippet:

~~~c#
string result = new Query().Select().ToSql();
~~~

SQL string Output:

~~~sql
SELECT * FROM [table]
~~~

### 10.2. Specific Columns

Code Snippet:

~~~c#
string[] columns = { "col1", "col2", "col3" };

string result = new Query().Select(columns).ToSql();
~~~

Or

~~~c#
string result = new Query().Select("col1", "col2", "col3").ToSql();
~~~

SQL string Output:

~~~sql
SELECT [col1], [col2], [col3]
~~~

## 11. Set Clause

### 11.1. With Values in Dictionary

Code Snippet:

~~~c#
var values = new Dictionary<string, object?>
{
    { col1, 0 },
    { col2, "Test" },
    { col3, null }
};
string result = new Query().Set(values).ToSql();
~~~

SQL string Output:

~~~sql
 SET
[col1] = 0, [col2] = 'Test', [col3] = NULL
~~~

## 12. Union Clause

### 12.1. Simple Union

Code Snippet:

~~~c#
string result = new Query().Union().ToSql();
~~~

SQL string Output:

~~~sql
 UNION
~~~

### 12.2. Union All

Code Snippet:

~~~c#
string result = new Query().UnionAll().ToSql();
~~~

SQL string Output:

~~~sql
 UNION ALL
~~~

## 13. Update Statement

### 13.1. With Schema and Table

Code Snippet:

~~~c#
string result = new Query().Update("schema", "table").ToSql();
~~~

SQL string Output:

~~~sql
UPDATE [schema].[table]
~~~

### 13.2. With Table Only

Code Snippet:

~~~c#
string result = new Query().Update("table").ToSql();
~~~

SQL string Output:

~~~sql
UPDATE [table]
~~~

## 14. Values Clause

Code Snippet:

### 14.1. With One-Index Array (Vector)

~~~c#
object?[] newValues = { 0, "Test", null };

string result = new Query().Values(newValues).ToSql();
~~~

SQL string Output:

~~~sql
 VALUES (0, 'Test', NULL)
~~~

### 14.2. With Two-Index Array (Matrix)

Code Snippet:

~~~c#
object?[][] newValues =
{
    new object?[] { 0, "Test1", null },
    new object?[] { 1, "Test2", 0.123 }
};

string result = new Query().Values(newValues).ToSql();
~~~

SQL string Output:

~~~sql
 VALUES (0, 'Test1', NULL), (1, 'Test2', 0.123)
~~~

## 15. Where Clause

### 15.1. With Condition Object

Code Snippets:

~~~c#
var conditions = new Condition()
    .GreaterEqual("col1", 1).And
    .IsNull("col2");
    
string result = new Query().Where(condition).ToSql();
~~~

SQL string Output:

~~~sql
 WHERE ([col1] >= 1 AND [col2] IS NULL)
~~~

### 15.2. With Condition Lambda

Code Snippets:

~~~c#
string result = new Query().Where(cond => cond
    .GreaterEqual("col1", 1).And
    .IsNull("col2")
).ToSql();
~~~

SQL string Output:

~~~sql
 WHERE ([col1] >= 1 AND [col2] IS NULL)
~~~