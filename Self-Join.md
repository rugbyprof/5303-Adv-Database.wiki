Some other joins:
`INNER JOIN`
`LEFT JOIN`
`RIGHT JOIN` 

However, there is a special case that you can join a table to itself, which is known as `SELF JOIN`.

You use self join when you want to combine records with other records in the same table. To perform the self join operation, you must use a table alias to help MySQL distinguish the left table from the right table of the same table.

### MySQL Self Join Examples

Let’s take a look at the _employees_ table in the [sample database](https://github.com/rugbyprof/5303-Adv-Database/wiki/Sample-Database)

In the _employees_ table, we store not only employees data but also organization structure data. The _reportsto_ column is used to determine the manager ID of an employee.

![](https://s3.amazonaws.com/f.cl.ly/items/3T3P1G0P1F0a3m3W1U1u/mysql-self-join-employees-table.png)

In order to get the whole organization structure, we can join the employees table to itself using the employeeNumber and reportsTo columns. The employees table has two roles: one is Manager and the other is Direct Report.

```sql
SELECT CONCAT(m.lastname,', ',m.firstname) AS 'Manager',
       CONCAT(e.lastname,', ',e.firstname) AS 'Direct report' 
FROM employees e
INNER JOIN employees m ON m.employeeNumber = e.reportsto
ORDER BY manager
mysql self join example
```

![](https://s3.amazonaws.com/f.cl.ly/items/2m0p2h1L0q3I3g3X1E3M/mysql-self-join-example.png)

In the above example, we only see _employees_ who have a manager. However, we don’t see the top manager because his name is filtered out due to the `INNER JOIN` clause. The top manager is the employee who does not have a manager or his manager no. is `NULL`.

Let’s change the `INNER JOIN` clause to the `LEFT JOIN` clause in the query above to include the top manager. We also need to use the IFNULL function to display the top manager if the manger’s name is NULL.

```sql
SELECT IFNULL(CONCAT(m.lastname,', ',m.firstname),'Top Manager') AS 'Manager',
       CONCAT(e.lastname,', ',e.firstname) AS 'Direct report' 
FROM employees e
LEFT JOIN employees m ON m.employeeNumber = e.reportsto
ORDER BY manager DESC
mysql self join with left join
```

![](https://s3.amazonaws.com/f.cl.ly/items/3L36192j0t3k2w1N1U2X/mysql-self-join-with-left-join.png)


By using MySQL self join, we can display a list of customers who locate in the same city by joining the  customers table to itself.

```sql
SELECT c1.city,
       c1.customerName,
       c2.customerName
FROM customers c1
INNER JOIN customers c2 
ON c1.city = c2.city AND
   c1.customername <> c2.customerName 
ORDER BY c1.city
mysql self join customers same city
```

We joined the customers table to itself with the following join conditions:

* `c1.city = c2.city` to make sure that both customers have the same city
* `c.customerName <> c2.customerName` to ensure that we don’t get the same customer.

In this tutorial, we have introduced you to MySQL self join that allows you to join a table to itself by using `INNER JOIN` or `LEFT JOIN` clauses.