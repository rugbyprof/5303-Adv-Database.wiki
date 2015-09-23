## Stored Procedures

Writing the first MySQL stored procedure We are going to develop a simple stored procedure named `GetAllProducts()` to help you get familiar with the syntax. The `GetAllProducts()` stored procedure selects all products from the products table.

```sql
 DELIMITER //
 CREATE PROCEDURE GetAllProducts()
   BEGIN
   SELECT *  FROM products;
   END //
 DELIMITER ;
```

Let’s examine the stored procedure in greater detail:

* The first command is `DELIMITER //`, which is not related to the stored procedure syntax. The `DELIMITER` statement changes the standard delimiter which is semicolon `( ; )` to another. In this case, the delimiter is changed from the semicolon `( ; )` to double-slashes `//`. Why do we have to change the delimiter? Because we want to pass the stored procedure to the server as a whole rather than letting mysql tool to interpret each statement at a time.  Following the `END` keyword, we use the delimiter `//` to indicate the end of the stored procedure. The last command ( `DELIMITER;`) changes the delimiter back to the standard one.

* We use the `CREATE PROCEDURE` statement to create a new stored procedure. We specify the name of stored procedure after the `CREATE PROCEDURE` statement. In this case, the name of the stored procedure is GetAllProducts. We put the parentheses after the name of the stored procedure.

* The section between `BEGIN` and `END` is called in the body of the stored procedure. You put the declarative SQL statements in the body to handle business logic. In this stored procedure, we use a simple `SELEC`T statement to query data from the products table.


It’s kind of tedious to write the stored procedure in mysql client tool, especially when the stored procedure is complex. Most of the GUI tools for MySQL allow you to create new stored procedures via an intuitive interface.

### Calling Stored Procedures

In order to call a stored procedure, you use the following SQL command:

```sql
CALL STORED_PROCEDURE_NAME()
```

You use the `CALL` statement to call a stored procedure e.g., to call the `GetAllProducts` stored procedure, you use the following statement:

```sql
CALL GetAllProducts();
```

If you execute the statement above, you will get all products in the products table. 

![](https://s3.amazonaws.com/f.cl.ly/items/0S3m0V3J0a0M3A3h3G3O/stored_proc_out.png)

