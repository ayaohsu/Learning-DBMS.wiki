Relational algebra is a mathematical query language associated with relational model. It defines operators which accept (one or two) relation instances as arguments and returns a relation instance as the result.

### Basic Operators
Select Operator (σ): returns a subset of tuples from relation  
```
σ rating > 8 (S1)
```
Project Operator (π): project specific columns   
```
π sname, rating (S1)
```
Union Operator (∪): returns a relation instance containing tuples that occur in either relation instance. Both of the operands need to be union-compatible:
  - same number of fields
  - corresponding fields have the same domain
```
S1 U S2
```
Intersection (∩)  
Difference (-)  
