* Source (big diagram) [Data Visualization](https://plus.google.com/111053008130113715119/posts/5TdpUKQXxpu)
* Source: (content) [blog.codinghoror.com](http://blog.codinghorror.com/a-visual-explanation-of-sql-joins/)

![](https://s3.amazonaws.com/f.cl.ly/items/412U0W1S3c0H2V3z2Y3C/BHVicYICMAAdHGv.jpg)



I love the concept, though, so let's see if we can make it work. Assume we have the following two tables. Table A is on the left, and Table B is on the right. We'll populate them with four records each.

```
id name       id  name
-- ----       --  ----
1  Pirate     1   Rutabaga
2  Monkey     2   Pirate
3  Ninja      3   Darth Vader
4  Spaghetti  4   Ninja
```
Let's join these tables by the name field in a few different ways and see if we can get a conceptual match to those nifty Venn diagrams. 

### Inner Join

![](https://s3.amazonaws.com/f.cl.ly/items/1O070G2r1I1x3q0Q1l0g/6a0120a85dcdae970b012877702708970c-pi.png)

An **Inner Join** produces only the set of records that match in both Table A and Table B.

```sql
SELECT * FROM TableA
INNER JOIN TableB
ON TableA.name = TableB.name
```

Result:

|id   |name     |    |   id|      name|
|:---:|:--------|----|:---:|:---------|
|1    |Pirate   |    |2    |Pirate   |
|3    |Ninja    |    |4    |Ninja    |

### Full Outer Join
![](https://s3.amazonaws.com/f.cl.ly/items/3z2r1F1c2o1a3W2n0d1D/6a0120a85dcdae970b012877702725970c-pi.png)

A **Full Outer Join** produces the set of all records in Table A and Table B, with matching records from both sides where available. If there is no match, the missing side will contain null.

```sql
SELECT * FROM TableA
FULL OUTER JOIN TableB
ON TableA.name = TableB.name
```

Result:

```
id    name       id    name
--    ----       --    ----
1     Pirate     2     Pirate
2     Monkey     null  null
3     Ninja      4     Ninja
4     Spaghetti  null  null
null  null       1     Rutabaga
null  null       3     Darth Vader
```

### Left Outer Join 
(aka Left Join)

![](https://s3.amazonaws.com/f.cl.ly/items/3H0W2y062t3k0K303700/6a0120a85dcdae970b01287770273e970c-pi.png)

A **Left outer join** produces a complete set of records from Table A, with the matching records (where available) in Table B. If there is no match, the right side will contain null.

```sql
SELECT * FROM TableA
LEFT OUTER JOIN TableB
ON TableA.name = TableB.name
```

Result:

```
id  name       id    name
--  ----       --    ----
1   Pirate     2     Pirate
2   Monkey     null  null
3   Ninja      4     Ninja
4   Spaghetti  null  null
```

### Left Outer Join (with exclusion)

![](https://s3.amazonaws.com/f.cl.ly/items/0P0X241n0j2q150H3145/6a0120a85dcdae970b012877702754970c-pi.png)

To produce the set of records only in Table A, but not in Table B, we perform the same left outer join, then **exclude the records** we don't want from the right side **via a where clause**. 

```sql
SELECT * FROM TableA
LEFT OUTER JOIN TableB
ON TableA.name = TableB.name
WHERE TableB.id IS null
```

Result:
```
id  name       id     name
--  ----       --     ----
2   Monkey     null   null
4   Spaghetti  null   null
```

### Full Outer Join (with exclusion)

![](https://s3.amazonaws.com/f.cl.ly/items/360Q0l3O1y3B161S192p/6a0120a85dcdae970b012877702769970c-pi.png)

To produce the set of records unique to Table A and Table B, we perform the same full outer join, then **exclude the records** we don't want from both sides **via a where clause**. 

### Cross Join

There's also a cartesian product or cross join, which as far as I can tell, can't be expressed as a Venn diagram:

```sql
SELECT * FROM TableA
CROSS JOIN TableB
```

This joins "everything to everything", resulting in 4 x 4 = 16 rows, far more than we had in the original sets. If you do the math, you can see why this is a very dangerous join to run against large tables.


