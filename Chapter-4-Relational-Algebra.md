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
Cross-Product (X): Each row of one relation instance is paired with each row of one relation instance. The schema of the result contains all the fields of first operand followed by all fields of the second.  
If the two instances have the same field name, the corresponding two fields of R X S are unnamed, and can be referred to solely by the position.   
```
R X S
```
Rename (p): unary operator to rename fields with a provided "rename list".
```
p( C(1 -> name1, 5-> name2), S1 X R1 )
```
Intersection (∩)  
Difference (-)  

Join ([><]): can be defined as a cross-product followed by selections and projections.  
```
R [><]c S  = σc(R X S)
```

