Logical propositions are a fundamental mechanism in the SQL language for grouping and filtering data. In fact, SQL would lose most of its purpose without logical propositions. In this library, we have the `Condition` class to deal with logical propositions building. In the following, you can check all available methods and possibilities for creating SQL conditions to be used in `WHERE`, `JOIN` and `HAVING` clauses.

# Basic Usage

First of all, we need to create the `Condition` object. To do that you will need to import the `SqlFluentBuilder` namespace
~~~c#
using SqlFluentBuilder;
~~~

After that, you are able to instantiate the class
~~~c#
var condition = new Condition();
~~~

Let us now begin with a very simple condition. Imagine that you want to filter some data based on a column's value that must equal some desired number, then you may simply write
~~~c#
condition.Equals("column", 1)
~~~

To see what this function produces, the library also provides the `ToSql` method on the `Condition` class. Thus, we obtain a SQL string by calling
~~~c#
string result = conditions.ToSql();
~~~

where the `result` string is
~~~sql
([column] = 1)
~~~

## Logical Connectors
Filtering data is not usually made using only one condition. In order to append more conditions to the builder we have to use the logical connectors `AND` and `OR`. These two are provided in the `Condition` class as well, but instead of methods, they are properties. Since they will never process any logic, just append things to the builder, there was no need to create methods for them. 

For a simple example of the usage of connectors, we can rewrite the previous condition and add two other conditions like this:
~~~c#
condition.Greater("column", 1).And.Less("column", -1).Or.Differs("column", 0)
~~~

Upon calling the `ToSql` method we get the SQL string
~~~sql
([column] > 1) AND ([column] < -1) OR ([column] != 0)
~~~

Also, note that the class does not allow calling the logical connectors sequentially. That is, the class protects you from writing things like `condition.And.And` which clearly does not make sense.

# List of Logical Conditions
Most of the following methods accept values of type `object?`. 
For simplicity, here we just use the default string `'value'` as a comparer value. 

## 1. ALL Operator
Code Snippet:
~~~c#
var subQuery = new Query().Select().From("table");
string sql = new Condition().All("column", Comparer.Greater, subQuery).ToSql();
~~~

SQL string Output:
~~~sql
([column] > ALL (SELECT * FROM [table]))
~~~

## 2. ANY Operator
Code Snippet:
~~~c#
var subQuery = new Query().Select().From("table");
string sql = new Condition().Any("column", Comparer.Greater, subQuery).ToSql();
~~~

SQL string Output:
~~~sql
([column] > ANY (SELECT * FROM [table]))
~~~

## 3. BETWEEN Operator
Code Snippet:
~~~c#
string sql = new Condition().Between("column", 0, 1).ToSql();
~~~

SQL string Output:
~~~sql
([column] BETWEEN 0 AND 1)
~~~

## 4. Difference Operator
Code Snippet:
~~~c#
string sql = new Condition().Differs("column", 'value').ToSql();
~~~

SQL string Output:
~~~sql
([column] != 'value')
~~~

## 5. Equality Operator
Code Snippet:
~~~c#
string sql = new Condition().Equals("column", 'value').ToSql();
~~~

SQL string Output:
~~~sql
([column] = 'value')
~~~

## 6. EXISTS Operator
Code Snippet:
~~~c#
var subquery = new Query().Select("column").From("Table");
string sql = new Condition().Exists(subquery).ToSql();
~~~

SQL string Output:
~~~sql
(EXISTS = (SELECT [column] FROM [table]))
~~~

## 7. Greater than Operator
Code Snippet:
~~~c#
string sql = new Condition().Greater("column", 0).ToSql();
~~~

SQL string Output:
~~~sql
([column] > 0)
~~~

## 8. Greater or Equal than Operator
Code Snippet:
~~~c#
string sql = new Condition().GreaterEqual("column", 0).ToSql();
~~~

SQL string Output:
~~~sql
([column] >= 0)
~~~

## 9. IN Operator
### 9.1. With array of values
Code Snippet:
~~~c#
string sql = new Condition().In("column", "value1", "value2", "value3").ToSql();
~~~
or
~~~c#
string[] values = {"value1", "value2", "value3"}
string sql = new Condition().In("column", values).ToSql();
~~~

SQL string Output:
~~~sql
([column] IN ('value1', 'value2', 'value3'))
~~~

### 9.2. With sub-query
Code Snippet:
~~~c#
var subquery = new Query().Select().From("Table");
string sql = new Condition().In("column", subquery).ToSql();
~~~

SQL string Output:
~~~sql
([column] IN (SELECT * FROM [table]))
~~~

## 10. IS NOT NULL Operator
Code Snippet:
~~~c#
string sql = new Condition().IsNull("column").ToSql();
~~~

SQL string Output:
~~~sql
([column] IS NOT NULL)
~~~

## 11. IS NULL Operator
Code Snippet:
~~~c#
string sql = new Condition().IsNull("column").ToSql();
~~~

SQL string Output:
~~~sql
([column] IS NULL)
~~~

## 12. Less or Equal than Operator
Code Snippet:
~~~c#
string sql = new Condition().LessEqual("column", 0).ToSql();
~~~

SQL string Output:
~~~sql
([column] <= 0)
~~~

## 13. Less than Operator
Code Snippet:
~~~c#
string sql = new Condition().Less("column", 0).ToSql();
~~~

SQL string Output:
~~~sql
([column] < 0)
~~~

## 14. LIKE Operator
Code Snippet:
~~~c#
string sql = new Condition().Like("column", 'value').ToSql();
~~~

SQL string Output:
~~~sql
([column] LIKE "value")
~~~

## 15. Nested Conditions
Code Snippet:
~~~c#
string sql = new Condition().Nested(subcondition => subcondition
        .Greater("column", 0)
        .And
        .Less("column", 1)
    ).ToSql();
~~~

SQL string Output:
~~~sql
(([column] > 0) AND ([column] < 1))
~~~

## 16. NOT BETWEEN Operator
Code Snippet:
~~~c#
string sql = new Condition().NotBetween("column", 0, 1).ToSql();
~~~

SQL string Output:
~~~sql
([column] NOT BETWEEN 0 AND 1)
~~~

## 17. NOT IN Operator
### 17.1. With Array of Values
Code Snippet:
~~~c#
string sql = new Condition().NotIn("column", "value1", "value2", "value3").ToSql();
~~~
or
~~~c#
string[] values = {"value1", "value2", "value3"}
string sql = new Condition().NotIn("column", values).ToSql();
~~~

SQL string Output:
~~~sql
([column] NOT IN ('value1', 'value2', 'value3'))
~~~

### 17.2. With sub-query
Code Snippet:
~~~c#
var subquery = new Query().Select().From("Table");
string sql = new Condition().NotIn("column", subquery).ToSql();
~~~

SQL string Output:
~~~sql
([column] NOT IN (SELECT * FROM [table]))
~~~

## 18. LIKE Operator
Code Snippet:
~~~c#
string sql = new Condition().Like("column", 'value').ToSql();
~~~

SQL string Output:
~~~sql
([column] LIKE 'value')
~~~