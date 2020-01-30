### The Relational Model
- Definition: a database is a collection of one or more relations, which each relation is a table with rows and columns
- Other Models: hierarchical model and network model
- A relation consists of a relation __schema__ and a relation __instance__. 
  - Schema describes column heads of table and domain
  - A table is an instance of a relationship
- No two tuples (rows) are identical - each relation is defined to be a _set_ of unique tuples.
```
schema:
  Students(sid: string, name: string, login: string, age: integer, gpa: real)
```
- __Data Definition Language__: Data Definition Language actually consists of the SQL commands that can be used to define the database schema. Example commands (Create, Drop, Alter, etc.)

```
  Create TABLE Students (sid CHAR(20),
                         name CHAR(30), 
                         login CHAR(20),
                         age INTEGER,
                         gpa REAL)
```
- __Data Manipulation Language__: The SQL commands that deals with the manipulation of data present in database belong to DML. This includes most of the SQL statements (SELECT, INSERT, DELETE, UPDATE).
```
  INSERT 
  INTO Students (sid, name, login, age, gpa) 
  VALUES (53688, 'Smith', 'smith@ece.cornell.edu', 18, 3.9)
```

### Integrity Constraints
A integrity constrain is a condition specified on a database schema and restricts the data that can be stored in an instance of the database. If a database instance satisfies all the ICs, it is a legal instance.
- Key Constraints
  - A minimal set of fields that uniquely identifies a tuple is called candidate key, or __key__
  - __Key Constrains__:
    - Two distinct tuples cannot have identical values in all the fields of a key
    - No subset of the fields in a key is a unique identifier for a tuple
  - __superkey__: a set of fields that contains a key. The set of all fields is always a superkey (every relation is guaranteed to have a key)
  - __primary key__: A database designer can identify a primary key from all of the available candidate keys. 

```
  CREATE TABLE Students (sid CHAR(20),
                         name CHAR(30), 
                         login CHAR(20),
                         age INTEGER,
                         gpa REAL,
                         PRIMARY KEY (sid))
```

- Foreign Key Constraints
  - Foreign key: Set of fields in one relation that is used to refer to a primary key in order to identify a tuple in another relation. 

```
  CEATE TABLE Enrolled (studentId CHAR(20),
                        courseId CHAR(20),
                        grade CHAR(10),
                        PRIMARY KEY (studentId, courseId),
                        FOREIGN KEY (studentId) REFERENCES Students)
```

- Participation constraint
  - It specifies that each entity in the entity set must compulsorily participate in at least one relationship instance in that relationship set.
  - It is also called as mandatory participation.
  - Example: In `DepartmentManager` table, since each department (entity) needs to have a manager (management relationship), the manager ssn is NOT NULL in the relation.
  - If we have Department and Manage as two distinct tables, the participation constrains cannot be capture unless using table constraints or assertions, which is expensive.

```
CREATE TABLE DepartmentManager ( did         INTEGER,
                                 dname       CHAR(20),
                                 budget      REAL,
                                 managerSSN  CHAR(11) NOT NULL,
                                 since       DATE,
                                 PRIMARY KEY (did),
                                 FOREIGN KEY (managerSSN  ) REFERENCES Employees)
```

### View
A view is a table whose rows are not explicitly stored in the database but are computed as needed from a view definition.
Views are valuable in the context of security: we can define views that give a group of users access to just the information they are allowed to see. DBMS can give the users privilege to see the views but not the underlying tables.

```
CREATE VIEW A-Students (name, sid, course)
       AS SELECT S.sname, S.sid, E.cid
       FROM Students, S, Entrolled E
       WHERE S.sid = E.studid AND E.grade = "A"
```

### Destroying and Altering Relations
- Destroy the relation `Students`. The schema information and the tuples are deleted.
```
DROP TABLE Students
```
- The schema is altered by adding a new field; every tuple in the current instance is extended with a null value in the new field.
```
ALERT TABLE Students ADD COLUMN firstYear: integer
```