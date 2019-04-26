### Database Design
- __Requirements Analysis__: To understand what data is to be stored in the database, what application needs to be built on top of it, and what operations are required.
- __Conceptual Database Design__: To develop a high-level description of data. One of the tool to use is __ER Model__.
  - Entity-relationship data model describes interrelated things of interest in a specific domain of knowledge. It is composed of entity types and specifies relationships that can exist between entities.
- __Logical Database Design__: To convert the conceptual database design into a database schema

### ER Terminologies
- Entity: an object in the real world that is distinguishable from other objects. A collection of such similar entities is called an entity set.
- Attribute: is a property that describes the entity. All entities in a given entity set have the same attributes.
- Relationship: is an association among more than one entities. For example, a `Works_In` relationship involves two entities: a employee entity works in a department entity. A set of similar relationships is called relationship set. A relationship is a set of  a set of tuples with one component for each related entity set. __A relationship is uniquely identified by the participating entities__.

### Constraints
- __Key constraints__: Each department has at most one manager. Given a department entity, we can uniquely identifies a relationship in the `Manages` relationship set. 
  - In diagram, it is represented by arrow from the entity set to the relationship set.
- __Participation constraints__: Each department is required to have a manager. The participation of the entity set `Departments` in the relationship set `Manages` is said to be total. A participation that is not total is said to be partial (ex: `Employees` set in `Manages`: not every employee manages a department)
  - In diagram, it is represented by thick line between the entity set and the relationship set.

### Weak entity
A weak entity is an entity that cannot be uniquely identified by its attributes alone; therefore, it must use a foreign key in conjunction with its attributes to create a primary key. The foreign key is typically a primary key of an entity it is related to. The __partial key__ in the weak entity set is combined with the foreign key to uniquely identifying the relationship.

For example, `Dependents` is a weak entity set. The employees can purchase insurance policies to cover their dependents. We don't care about the dependents really, only their insurance policies which relates to their employees.

The following restrictions must hold:
- The owner entity set and the weak entity set must participate in a one-to-many relationship set (one owner entity is associated with one or more weak entities)
- The weak entity must have total participation in the identifying relationship sets.

In diagram, it is represented by thick line encapsulating the relationship.

_How to draw the diagram in 3.8 case study: book, customer, order_
- This will be a `is_for` relationship for two entity sets: `Orders` and `Books`, whereas `Customer` is just an attribute of `Orders`
- How can I represent this foreign key relationship?