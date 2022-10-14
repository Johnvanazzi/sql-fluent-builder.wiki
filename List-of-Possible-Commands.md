Here follows a list of all the most representative commands that will help you write complex queries. This list intends to be a repository of the expected behaviour of the query class. Feel free to mix these examples, whenever possible and allowed, to get what you want.

## Simple Select

### 1. Select all columns

Code Snippet:
~~~c#
string result = new Query().Select().From("table").ToSql();
~~~

SQL string Output:
~~~sql
SELECT * FROM [table]
~~~

### 2. Select specific columns
Code Snippet:
~~~c#
var columns = new string[] { "col1", "col2", "col3" };

string result = new Query().Select(columns).From("table").ToSql();
~~~

SQL string Output:
~~~sql
SELECT [col1], [col2], [col3] FROM [table]
~~~

