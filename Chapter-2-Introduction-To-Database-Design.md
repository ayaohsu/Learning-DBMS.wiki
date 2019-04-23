### Database Design
- __Requirements Analysis__: To understand what data is to be stored in the database, what application needs to be built on top of it, and what operations are required.
- __Conceptual Database Design__: To develop a high-level description of data. One of the tool to use is __ER Model__.
  - Entity-relationship data model describes interrelated things of interest in a specific domain of knowledge. It is composed of entity types and specifies relationships that can exist between entities.
- __Logical Database Design__: To convert the conceptual database design into a database schema

### ER Terminologies
- Entity: an object in the real world that is distinguishable from other objects. A collection of such similar entities is called an entity set.
- Attribute: is a property that describes the entity. All entities in a given entity set have the same attributes.
- Relationship: is an association among more than one entities. For example, a `Works_In` relationship involves two entities: a employee entity works in a department entity. A set of similar relationships is called relationship set.

_How to draw the diagram in 3.8 case study: book, customer, order_