

## Armstrong's Axioms

William W. Armstrong established a set of rules which can be used to infer the functional dependencies in a relational database.

If **_F_** is a set of functional dependencies then the closure of _**F**_, denoted as _**F<sup>+</sup>**_, is the set of all functional dependencies logically implied by _**F**_. Armstrong's Axioms are a set of rules, that when applied repeatedly, generates a closure of functional dependencies.

*   **Reflexive rule** 
− If alpha is a set of attributes and beta is_subset_of alpha, then alpha holds beta 
- (or)
- If A is a set of attributes, and B is a set of attributes that are completely contained in A, then A implies B.

*   **Augmentation rule** 
− If a → b holds and y is attribute set, then ay → by also holds. That is adding attributes in dependencies, does not change the basic dependencies.
- (or)
- If A implies B, and C is a set of attributes, then if A implies B, then AC implies BC.

*   **Transitivity rule** 
− Same as transitive rule in algebra, if a → b holds and b → c holds, then a → c also holds. a → b is called as a functionally that determines b.
- (or)
- If A implies B and B implies C, then A implies C.

These can be simplified if we also use:

- _**Union rule**_ :If A implies B and A implies C, the A implies BC.
- _**Decomposition rule**_ :If A implies BC then A implies B and A implies C.
- _**Pseudotransitivity rule**_ :If A implies B and CB implies D, then AC implies D.

### Trivial Functional Dependency

*   **Trivial** − If a functional dependency (FD) X → Y holds, where Y is a subset of X, then it is called a trivial FD. Trivial FDs always hold.
*   **Non-trivial** − If an FD X → Y holds, where Y is not a subset of X, then it is called a non-trivial FD.
*   **Completely non-trivial** − If an FD X → Y holds, where x intersect Y = Φ, it is said to be a completely non-trivial FD.

## Normalization

If a database design is not perfect, it may contain anomalies, which are like a bad dream for any database administrator. Managing a database with anomalies is next to impossible.

*   **Update anomalies** − If data items are scattered and are not linked to each other properly, then it could lead to strange situations. For example, when we try to update one data item having its copies scattered over several places, a few instances get updated properly while a few others are left with old values. Such instances leave the database in an inconsistent state.
*   **Deletion anomalies** − We tried to delete a record, but parts of it was left undeleted because of unawareness, the data is also saved somewhere else.
*   **Insert anomalies** − We tried to insert data in a record that does not exist at all.

Normalization is a method to remove all these anomalies and bring the database to a consistent state.

### First Normal Form ([1NF](https://github.com/rugbyprof/5303-Adv-Database/wiki/1NF))
As per First Normal Form, no two Rows of data must contain repeating group of information i.e each set of column must have a unique value, such that multiple columns cannot be used to fetch the same row. Each table should be organized into rows, and each row should have a primary key that distinguishes it as unique.

### Second Normal Form ([2NF](https://github.com/rugbyprof/5303-Adv-Database/wiki/2NF))

As per the Second Normal Form there must not be any partial dependency of any column on primary key. It means that for a table that has concatenated primary key, each column in the table that is not part of the primary key must depend upon the entire concatenated key for its existence.

### Third Normal Form ([3NF](https://github.com/rugbyprof/5303-Adv-Database/wiki/3NF))

Third Normal form applies that every non-prime attribute of table must be dependent on primary key, or we can say that, there should not be the case that a non-prime attribute is determined by another non-prime attribute. So this transitive functional dependency should be removed from the table and also the table must be in Second Normal form.

