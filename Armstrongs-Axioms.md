## Armstrong's Axioms

William W. Armstrong established a set of rules which can be used to infer the functional dependencies in a relational database.

If **_F_** is a set of functional dependencies then the closure of _**F**_, denoted as _**F<sup>+</sup>**_, is the set of all functional dependencies logically implied by _**F**_. Armstrong's Axioms are a set of rules, that when applied repeatedly, generates a closure of functional dependencies.

*   **Reflexive rule** <br>
− If alpha is a set of attributes and beta is_subset_of alpha, then alpha holds beta 
- (or)
- If A is a set of attributes, and B is a set of attributes that are completely contained in A, then A implies B.

*   **Augmentation rule** <br>
− If a → b holds and y is attribute set, then ay → by also holds. That is adding attributes in dependencies, does not change the basic dependencies.
- (or)
- If A implies B, and C is a set of attributes, then if A implies B, then AC implies BC.

*   **Transitivity rule** <br>
− Same as transitive rule in algebra, if a → b holds and b → c holds, then a → c also holds. a → b is called as a functionally that determines b.
- (or)
- If A implies B and B implies C, then A implies C.

These can be simplified if we also use:

- _**Union rule**_ :If A implies B and A implies C, the A implies BC.
- _**Decomposition rule**_ :If A implies BC then A implies B and A implies C.
- _**Pseudotransitivity rule**_ :If A implies B and CB implies D, then AC implies D.