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

Recall our `Students` table, if we want to write a simple insert we just have to use the query object along with the proper SQL clauses. To add a new student whose Name is Daniel and whose Id is 4 we can write:
~~~c#
var newRow = new object?[] { 4, "Daniel" };

query.InsertInto("Students").Values(newRow);
~~~

By calling `ToSql()` we now get the following SQL string:
~~~sql
INSERT INTO [Students] VALUES (4, 'Daniel')
~~~

What about adding several rows at once or defining which rows go to the statement? For that, we have overloads for the `Values` and `InsertInto` methods, respectively. We have overloads for basically anything you might need. The possibilities are covered in our [List of Possible Commands](List-of-Possible-Commands).

The two remaining statements are a little more tricky than the previous ones. Delete and Update statements are potentially dangerous without a WHERE clause unless you are certain of what you are doing. Therefore, we have a new point of complexity due to the possibility of writing logical conditions within the WHERE clause. For that purpose, we provide the `Condition` class which enables writing SQL logical conditions in a fluent manner.

We will be giving a very simple example of how to use the `Condition` class here. Complex examples are carried over [Creating Logical Conditions](Creating-Logical-Conditions). 

Let us proceed to the DELETE example. Imagine now that we want to remove our newly inserted student Daniel using his Id. Then we need simply to write
~~~c#
query.DeleteFrom("Students").Where(condition => condition.Equals("Id", 4));
~~~

which will yield the SQL string
~~~sql
DELETE FROM [Students] WHERE ([Id] = 4)
~~~

Observe that we used a Lambda expression in the `Where` method to create our condition. We could also have passed an instance of the condition class.

Finally, for the UPDATE statement example, we can update the name of one of our students. We can change the name of student number 2 from Bob to Barbara, and its Id to 5. We accomplish this by
~~~c#
var newValues = new Dictionary<string, object?>
{
    {"Id", 5},
    {"Name", "Barbara"}
};

query.Update("Students").Set(newValues).Where(condition => condition.Equals("Id", 2));
~~~

Upon calling the `ToSql` method, this yields
~~~sql
UPDATE [Students] SET [Id] = 5, [Name] = 'Barbara' WHERE ([Id] = 2)
~~~
