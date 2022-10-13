## Creating the Query object

To begin with, we need to import the package in the desired file by calling

~~~c#
using SqlFluentBuilder;
~~~

allowing us to create a new `Query` object

~~~c#
var query = new Query();
~~~

## Using the Query object
The `Query` class is the main feature of this package. This class is responsible for implementing all SQL statements and clauses and converting the user commands into a final SQL string representation of the query.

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

where the `rawQuery` string will look precisely like this:
~~~sql
SELECT * FROM [Students]
~~~

Okay, that seems fine. But what happened behind the scenes here? The `Query` class has a private `StringBuilder` (from `System.Text`) field which is initialized when the class is instantiated. Every public method you call from the `Query` will do some logic to create a proper string and append it to this string builder. Once you have finished your query and made a call to the `ToSql()` method, the query builder will get the string representation of its `StringBuilder` field. Therefore, we are leveraging all features of the StringBuilder class here.

## Clearing the Query
The `Query` class also has the `Clear()` method. As the name suggests, it clears the StringBuilder field of all commands called previously. Hence you will be able to reuse the same `Query` instance as many times as you want. To call the `Clear` method, you have to do it in a separate statement, that is:
~~~c#
query.Clear();
~~~

The method is only visible within the `Query` class context and is not applicable through SQL statements/clauses. Thus, you are not allowed to do things such as:
~~~c#
query.Select().From("Students").Clear();
~~~

and there is no point in doing so whatsoever.

## More on Basic Statements
So far we have just seen the SELECT statement and thus is worth seeing more on the remaining important SQL statements: INSERT, DELETE and UPDATE. We shall continue with INSERT. 

Recall our `Students`table, if we want to write a simple insert we just have to use the query object along with the proper SQL clauses. To add a new student whose Name is Daniel and Id is 4 we can write:
~~~c#
var newRow = new object?[] { 4, "Daniel" };

query.InsertInto("Students").Values(newRow);
~~~

By calling `ToSql()` we now get the following SQL string:
~~~sql
INSERT INTO [Students] VALUES (4, 'Daniel')
~~~

What about adding several rows at once or defining which rows goes to the statement? For that We have overloads for `Values` and `InsertInto` methods, respectively. We have overloads for basically anything you might need. The possibilities are covered in our [List of Possible Commands](List-of-Possible-Commands).

The two remaining statements are a little more tricky than the previous. Delete and Update statements are potentially dangerous without a WHERE clause, unless you know what you are doing. Thus, we have added a new point of complexity due to the possibility of writing logical conditions whithin the WHERE clause. For that purpose we provide the `Condition` class which enables writing SQL logical conditions in a fluent manner.