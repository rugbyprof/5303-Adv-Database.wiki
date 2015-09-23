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

![](https://s3.amazonaws.com/f.cl.ly/items/3z2r1F1c2o1a3W2n0d1D/6a0120a85dcdae970b012877702725970c-pi.png)
![](https://s3.amazonaws.com/f.cl.ly/items/3H0W2y062t3k0K303700/6a0120a85dcdae970b01287770273e970c-pi.png)
![](https://s3.amazonaws.com/f.cl.ly/items/0P0X241n0j2q150H3145/6a0120a85dcdae970b012877702754970c-pi.png)
![](https://s3.amazonaws.com/f.cl.ly/items/360Q0l3O1y3B161S192p/6a0120a85dcdae970b012877702769970c-pi.png)









Source: http://blog.codinghorror.com/a-visual-explanation-of-sql-joins/