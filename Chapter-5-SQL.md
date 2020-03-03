__Structured Query Language__ is a domain specific language used for manipulating data in relational DBMS. It is not a programming language. You cannot purely use SQL to write an application. It is not "Turing Complete". The domain is very specifically among relational database.  

SQL is a ISO standard, its latest version is SQL:2016.  

### Basic SQL Query
```
SELECT [DISTINCT] target-list
FROM relation-list
WHERE qualification
```
_conceptual evaluation strategy_: a way to evaluate the query that is easy to understand rather than efficient.  
1. Compute the cross-product of the tables in the from-list.  
2. Delete rows in the cross-product that fail the qualification conditions.  
3. Delete all columns that do not appear in the select list.   
4. If DISTINCT is specified, eliminate duplicate rows.  

The result is a __multiset__ of rows.  

__Relationship to relation algebra__: SELECT clause is actually projection in relational database, and selection is put in WHERE clause. This is a historical accident unfortunately.  

__Alias__: the variable following AS keyword. Ex: `SELECT s.rating AS sailor_rating`  

The explicit use of instance variables (`FROM sailors s`) is considered a good practice to improve the readability.  

__Pattern matching__: LIKE. % stands for zero or more arbitrary characters and _ stands for exactly one arbitrary character.  

**Nested Query**: a query that has another query embedded within it; the embedded query is called a subquery. This is one of the most powerful features of SQL.  

**SET operators**: 
UNION, INTERSECT, AND EXCEPT (distinct rows existing in the left but not in the right)  
The two relation instances need to have the same number of columns and compatible data types ("union compatible" in relational algebra)  

#### Examples
3 Relation instances:   
- Sailors (sid, sname, rating, age)  
- Boats (bid, bname, color)  
- Reserves (sid, bid, date)  

_Find the names of sailors who have reserved both a red and a green boat._  
```
SELECT s.name
FROM Sailors s, Boats b1, Reserves r1, Boats b2, Reserves r2
WHERE s.sid = r1.sid AND r1.bid = b1.bid AND b1.color = "red"
AND s.sid = r2.sid AND r2.bid = b2.bid AND b2.color = "green"
```
We can think of r1 and b1 as rows that prove that sailor has reserved a red boat, and r2 and b2 similarly proves that same sailor has reserved a green boat.

Equivalent to:
```
SELECT s.name
FROM Sailors s, Boats b, Reserves r
WHERE s.sid = r.sid AND r.bid = b.bid AND b.color = "red"
INTERSECT
SELECT s.name
FROM Sailors s1, Boats b1, Reserves r1
WHERE s1.sid = r1.sid AND r1.bid = b1.bid AND b1.color = "red"

```

_Find sailors whose rating is better than some sailor called Horatio._
```
SELECT s.sid
FROM Sailors s
WHERE s.rating > ANY (SELECT s2.rating
                      FROM Sailors s2
                      WHERE s2. name = "Horatio")
```
This will compute all the sailor's IDs which has a larger rating than the lowest Horatio.  
What if there is no Horatio? s.rating > ANY ... is defined to return false, and the query returns an empty set. 

The `operator + ANY` returns true if any of the subquery values meets the condition.  
The `operator + ALL` returns true of all subquery values meet the condition.  

_Find the sailor with highest rating._
```
SELECT s.sid
FROM Sailors s
WHERE s.rating == ALL (SELECT s2.rating FROM Sailors s2)
```

### Aggregate Operators
COUNT, SUM, AVG, MAX, MIN  
If the SELECT clause uses an aggregate operation, then it must use only aggregate operations unless the query contains a GROUP BY clause. 
```
SELECT s.name, MAX(s.age)
FROM Sailors s
-- illegal query!
```

Conceptual Evaluation Strategy
- Compute the cross-product of relation-list.  
- Discard the resulting tuples if they fail qualification.  
- Delete attributes that are not in target-list.  
- Remaining tuples are partitioned into groups by the value of the attributes in the grouping-list.  
- Apply HAVING clause to each group to determine if the group is dropped.
- One answer is computed per group.  

#### Examples
_Count the number of different sailor names._  
```
SELECT COUNT(DISTINCT s.name) FROM Sailors s
```
_Find the age of the youngest sailor for each rating level._  
```
SELECT MIN(s.age)
FROM Sailors s
GROUP BY s.rating
```

#### NULL keyword
NULL is used for something unknown yet or inapplicable.  
Ex: a rating is not given yet to a sailor, a spouse name is not applicable for a single man, etc.  
The result of evaluating an unknown value is also unknown. Ex: `rating > 8` is unknown for sailors with rating unknown. Where clause eliminates rows that do not return true (i.e., which are false or NULL)
To test NULL: 
```
SELECT s.name
FROM Sailors s
WHERE rating IS NULL
```