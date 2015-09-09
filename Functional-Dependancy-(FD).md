## Functional Dependency

Functional Dependency is the starting point for the process of normalization. Functional dependency exists when a relationship between two attributes allows you to uniquely determine the corresponding attribute’s value. If _**X**_ is known, and as a result you are able to uniquely identify _**Y**_, there is functional dependency. Combined with keys, normal forms are defined for relations.

_**Examples**_

M Number determines Student Name:

`MNum → StuName`

Department Number and Job Rank determine Security Clearance:

`(DeptNum, JRank) → SecClear`

Social Security Number determines Employee Name and Salary:

`SSN → (EmpName, Salary)`

Additionally, the above can be read as:

`SSN → EmpName and SSN Salary`

Functional dependency (_**FD**_) is a set of constraints between two attributes in a relation. Functional dependency says that if two tuples have same values for attributes _**A1, A2,..., An**_, then those two tuples must have to have same values for attributes <br>_**B1, B2 , ... , Bn**_.

Functional dependency is represented by an arrow sign (_**→**_) that is, _**X→Y**_, where _**X**_ functionally determines _**Y**_. The left-hand side attributes determine the values of attributes on the right-hand side.

### Trivial Functional Dependency

*   **Trivial** − If a functional dependency (FD) X → Y holds, where Y is a subset of X, then it is called a trivial FD. Trivial FDs always hold.
*   **Non-trivial** − If an FD X → Y holds, where Y is not a subset of X, then it is called a non-trivial FD.
*   **Completely non-trivial** − If an FD X → Y holds, where x intersect Y = Φ, it is said to be a completely non-trivial FD.
