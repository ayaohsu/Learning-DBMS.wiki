__Structured Query Language__ is a domain specific language used for manipulating data in relational DBMS. It is not a programming language. You cannot purely use SQL to write an application. It is not "Turing Complete". The domain is very specifically among relational database.  

SQL is a ISO standard, its latest version is SQL:2016.  

### Basic SQL Query
```
SELECT [DISTINCT] select-list
FROM from-list
WHERE qualification
```
_conceptual evaluation strategy_: a way to evaluate the query that is easy to understand rather than efficient.  
1. Compute the cross-product of the tables in the from-list.  
2. Delete rows in the cross-product that fail the qualification conditions.  
3. Delete all columns that do not appear in the select list.   
4. If DISTINCT is specified, eliminate duplicate rows.  

The result is a __multiset__ of rows.  

__Relationship to relation algebra__: SELECT clause is actually projection in relational database, and selection is put in WHERE clause. This is a historical accident unfortunately.  

__Range variable__: the variable following AS keyword. Ex: `FROM Sailors AS s`  
The explicit use is considered a good practice to improve the readability.  

Pattern matching: LIKE. % stands for zero or more arbitrary characters and _ stands for exactly one arbitrary character.  
