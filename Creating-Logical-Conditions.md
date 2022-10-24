Logical propositions are a fundamental mechanism in the SQL language for grouping and filtering data. In fact, SQL would lose most of its purpose without logical propositions. In this library, we have the `Condition` class to deal with logical propositions building. In the following, you can check all available methods and possibilities for creating SQL conditions to be used in `WHERE`, `JOIN` and `HAVING` clauses.

# Baisc Usage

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

# List of Methods