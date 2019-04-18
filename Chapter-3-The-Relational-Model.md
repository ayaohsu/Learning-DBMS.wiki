### The Relational Model
- Definition: a database is a collection of one or more relations, which each relation is a table with rows and columns
- Other Models: hierarchical model and network model
- A relation consists of a relation schema and a relation instance. 
  - Schema: column heads and domain
  - Instance: a table is an instance of a relationship
```
schema:
  Students(sid: string, name: string, login: string, age: integer, gpa: real)
```
- Data Definition Language: Data Definition Language actually consists of the SQL commands that can be used to define the database schema. Example commands (Create, Drop, Alter, etc.)

```
  Create TABLE Students (sid CHAR(20),
                         name CHAR(30), 
                         login CHAR(20),
                         age INTEGER,
                         gpa REAL)
```
- Data Manipulation Language: The SQL commands that deals with the manipulation of data present in database belong to DML. This includes most of the SQL statements (SELECT, INSERT, DELETE, UPDATE).
```
  INSERT 
  INTO Students (sid, name, login, age, gpa) 
  VALUES (53688, 'Smith', 'smith@ece.cornell.edu', 18, 3.9)
```
