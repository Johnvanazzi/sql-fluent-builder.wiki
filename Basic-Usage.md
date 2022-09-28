## Creating the Query object

First of all, to use the query builder you will need to create a new instance of the Query object. To do that you have to import the package

~~~c#
using Lib.SqlQueryBuilder;
~~~

and then you just have to instantiate the Query class

~~~c#
var query = new Query();
~~~

## Using the Query object
The Query class is the main feature of this package. It is responsible for implementing all SQL statements and clauses and also converting the user commands into a final string representation of the query.

For now, let us assume that we have a table called **Students** having two columns: **Id** and **Name**
| Id | Name    |
| :---: | :---: |
| 1  | Alice   |
| 2  | Bob     |
| 3  | Charles |

We can write a simple SELECT command by using our newly created query object as follows
~~~c#
query.Select().From("Students");
~~~

There! We have just executed the builder. But wait a minute, we have not yet produced any SQL string result. So, how do we do that? Well, that's simple, we have to call the `ToSql()` method
~~~c#
string rawQuery = query.ToSql();
~~~

where the `rawQuery` string will look exactly like this:
~~~sql
SELECT * FROM [Students]
~~~

Okay, that's fine. But what happened behind the scenes here? The `Query` class has a private `StringBuilder` (from `System.Text`) field that is created when the class is instantiated. Every public method you call from the Query will process some logic and append it to this string builder. Once you have finished your query and make a call to the `ToSql()` method, the query builder will get the string representation of its `StringBuilder` field. Therefore, we are leveraging all features of the StringBuilder class here.

Besides of that, the Query class also has the `Clear()` method. It will clear its StringBuilder field of all previous commands called. Hence you will be able to reuse the same `Query` instance.



