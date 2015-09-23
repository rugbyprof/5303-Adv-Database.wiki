Source: http://www.mysqltutorial.org/mysql-inner-join.aspx

##Introducing MySQL INNER JOIN clause

The _**MySQL INNER JOIN**_ clause matches rows in one table with rows in other tables and allows you to query rows that contain columns from both tables.

The MySQL INNER JOIN clause an optional part of the `SELECT` statement. It appears immediately after the `FROM` clause.

Before using MySQL INNER JOIN clause, you have to specify the following criteria:

* First, you have to specify the main table that appears in the FROM clause.
* Second, you need to specify the table that you want to join with the main table, which appears in the INNER JOIN clause. Theoretically, you can join a table with many tables. However, for better query performance, you should limit the number of tables to join.
* Third, you need to specify the join condition or join predicate. The join condition appears after the keyword ON of the INNER JOIN clause. The join condition is the rule for matching rows between the main table and the other tables.

The syntax of the MySQL INNER JOIN clause is as follows:

```sql
SELECT column_list
FROM t1
INNER JOIN t2 ON join_condition1
INNER JOIN t3 ON join_condition2
...
WHERE where_conditions;
```

Let’s simplify the syntax above by assuming that we are joining two tables `T1` and `T2` using the `INNER JOIN` clause.

For each record in the `T1` table, the MySQL INNER JOIN clause compares it with each record of the `T2` table to check if both of them satisfy the join condition. When the join condition is matched, it will return that record that combine columns in either or both `T1` and `T2` tables.

Notice that the records on both `T1` and `T2` tables have to be matched based on the join condition. If no match found, the query will return an empty result set.

The logic is applied if we join more than 2 tables.

The following Venn diagram illustrates how the MySQL INNER JOIN clause works.

![](http://f.cl.ly/items/2n2z310r3o353E162q1L/mysql-inner-join-Venn-Diagram.png)
MySQL INNER JOIN Venn Diagram

### Avoid ambiguous column error in MySQL INNER JOIN

If you join multiple tables that have the same column name, you have to use table qualifier to refer to that column in the `SELECT` clause to avoid ambiguous column error. For example, if both   `T1` and `T2` tables have the same column named `C`; in the `SELECT` clause, you have to refer to `C` column using the table qualifiers as `T1.C` or `T2.C` .

To save time typing the table qualifiers, you can use table aliases in the query. For example, you can give the _verylongtablename_ table an alias `T` and refer to its columns using `T.column` instead of  _verylongtablename.column_.

### Examples of using MySQL INNER JOIN clause
Let’s take a look at two tables: _products_ and _productlines_ tables in the [sample database](https://github.com/rugbyprof/5303-Adv-Database/wiki/Sample-Databse).

![](http://f.cl.ly/items/1h02383X342Z2D340E06/mysql-inner-join-product-with-product-lines.png)


Now, if you want to get

* The product code and product name from the _products_ table.
* The text description of product lines from the  _productlines_ table.

You need to select data from both tables and match rows by comparing the _productline_ column from the _products_ table with the _productline_ column from the _productlines_ table  as the following query:

```sql
SELECT productCode,
       productName,
       textDescription
FROM products T1
INNER JOIN productlines T2 ON T1.productline = T2.productline;
MySQL INNER JOIN - Products Data Example
```
~[](http://f.cl.ly/items/2A3j3Z1P0J2f1B0R3p3w/mysql-inner-join-products-data.png)

We can get the order number, order status and total sales from the _orders_ and _orderdetails_ tables using the `INNER JOIN` clause with the `GROUP BY` clause as follows:

```sql
SELECT T1.orderNumber,
       status,
       SUM(quantityOrdered * priceEach) total
FROM orders AS T1
INNER JOIN orderdetails AS T2 ON T1.orderNumber = T2.orderNumber
GROUP BY orderNumber
MySQL INNER JOIN with GROUP BY
```

![](https://s3.amazonaws.com/f.cl.ly/items/2l2s1k2P0W452Y0p1j2q/MySQL-INNER-JOIN-with-GROUP-BY.png)