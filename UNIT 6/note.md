# Unit VI: Indexing and Query Processing

## 6. Introduction to Indexing and Query Processing

In a database system, large amounts of data are stored and retrieved frequently. Searching the entire database every time is inefficient.

**Indexing** improves the speed of data retrieval by creating special data structures that allow faster access to records.

**Query Processing** is the process of converting SQL queries into efficient execution plans and executing them to retrieve required data.

Main goals:

- Reduce query execution time
- Improve database performance
- Minimize storage access
- Select efficient execution methods


---

# 6.1 Basic Concepts of Indexing

## Index

An index is a database structure that improves the speed of searching records in a table.

An index stores:

- Search key values
- Pointers to corresponding records


Example:

Student Table:

|Student_ID|Name|Course|
|-|-|-|
|101|John|CS|
|102|Sam|IT|


Index:

|Student_ID|Record Address|
|-|-|
|101|Block 1|
|102|Block 2|


Instead of scanning the complete table, the system uses the index to find data quickly.


---

# Advantages of Indexing

## 1. Faster Data Retrieval

Search operations become faster.

Example:

Finding a student using Student_ID.


---

## 2. Reduced Disk Access

Indexes reduce the number of disk blocks that need to be read.


---

## 3. Improved Query Performance

Queries with search conditions execute faster.


Example:

```sql
SELECT *
FROM Student
WHERE Student_ID=101;
```


---

# Disadvantages of Indexing

## 1. Extra Storage

Indexes require additional disk space.


## 2. Slower Updates

Insert, update, and delete operations become slower because indexes must also be modified.


---

# Search Key

A search key is an attribute used to search records.

Example:

Student_ID in Student table.


Note:

A search key does not always have to be a primary key.


---

# 6.2 Indexing Structures

Different data structures are used to create indexes.


Main indexing structures:

- B+ Tree Index
- Hash Index
- Bitmap Index


---

# 1. B+ Tree Index

B+ Tree is a balanced tree structure used for indexing.

Features:

- All leaf nodes contain data pointers
- Height remains balanced
- Fast searching


Structure:

```
          Root
           |
     Internal Nodes
           |
       Leaf Nodes
```


Operations:

## Search

Finds record quickly.


## Insert

Adds new key value while maintaining balance.


## Delete

Removes key and reorganizes tree.


---

# Advantages of B+ Tree

- Efficient searching
- Supports range queries
- Dynamic structure


Example:

Finding all students with ID between 100 and 200.


---

# 2. Hash Index

Hashing uses a hash function to locate records.


Example:

Hash function:

```
Index = Key MOD Number_of_Buckets
```


Advantages:

- Very fast equality search


Example:

```sql
WHERE Student_ID = 101
```


Disadvantage:

Not suitable for range searches.


Example:

```sql
WHERE Student_ID > 100
```


---

# 3. Bitmap Index

Bitmap indexes use bit arrays.

Useful for attributes with limited values.


Example:

Gender:

|Gender|
|-|
|Male|
|Female|


Represented as:

Male:
```
1 0 1 0
```

Female:
```
0 1 0 1
```


Used in:

- Data warehouses
- Decision systems


---

# 6.3 Ordered and Unordered Indices


## Ordered Index

Records are stored in sorted order according to search key.


Example:

Student_ID:


101

102

103

104


Advantages:

- Faster range queries
- Supports sequential access


Example:

```sql
WHERE ID BETWEEN 101 AND 104
```


---

# Types of Ordered Index


## Primary Index

Created on primary key.

The table is physically ordered according to the index key.


Example:

Student_ID as primary key.


---

## Clustering Index

Created on a non-primary attribute where records are physically grouped.


Example:

Students grouped by Department.


---

## Secondary Index

Created on attributes that are not ordering attributes.


Example:

Index on Student_Name.


---

# Unordered Index

Records are not stored in sorted order.

Index entries point to actual records.


Advantages:

- Faster insertion
- Easy updates


Disadvantage:

- Slow range searches


---

# Comparison: Ordered vs Unordered Index


|Ordered Index|Unordered Index|
|-|-|
|Sorted data|Random data|
|Good for searching ranges|Good for exact matches|
|Slower insertion|Faster insertion|
|Uses more maintenance|Less maintenance|


---

# 6.4 Indexing of Temporal and Spatial Data


## Temporal Data Indexing

Temporal data represents information related to time.


Examples:

- Employee salary history
- Weather records
- Stock prices


Temporal queries:

Example:

Find salary of employee in 2025.


---

## Temporal Index Structures


## B-Tree Based Index

Used for time ranges.


Example:

Finding records between two dates.


---

## R-Tree Index

Used for multi-dimensional data.


---

# Spatial Data Indexing

Spatial data represents objects with locations or shapes.


Examples:

- Maps
- GPS data
- Geographic information systems (GIS)


---

# Spatial Index Structures


## R-Tree

Used for storing:

- Points
- Lines
- Regions


Example:

Finding restaurants near a location.


---

## Quad Tree

Divides space into smaller regions.


Used in:

- Maps
- Image processing


---

# 6.5 Indexing for Search


Search systems require fast retrieval of information.

Examples:

- Search engines
- Document databases
- Text retrieval systems


---

# Full Text Indexing

Used for searching words inside documents.


Example:

Searching:

"database systems"


The index stores:

Word → Document locations


---

# Inverted Index

An inverted index maps terms to documents.


Example:


Word:

Database


Documents:

Doc1, Doc5, Doc10


Used in:

- Search engines
- Information retrieval systems


---

# Keyword Indexing

Creates index based on important words.

Example:

Books database:

Keyword → Book location


---

# 6.6 Query Processing and Optimization


## Query Processing

Query processing converts SQL statements into efficient execution operations.


Example:

SQL Query:

```sql
SELECT Name
FROM Student
WHERE Age > 20;
```


Processing steps:

1. Parsing
2. Optimization
3. Execution


---

# Query Processing Steps


## 1. Parsing

Checks:

- SQL syntax
- Table names
- Attribute names


---

## 2. Translation

Converts SQL query into relational algebra.


---

## 3. Optimization

Finds the best execution plan.


---

## 4. Execution

Runs the selected plan.


---

# Query Optimization

Query optimization selects the most efficient way to execute a query.


Goals:

- Reduce execution time
- Reduce memory usage
- Reduce disk operations


---

# 6.6.1 Measures of Query Cost


Query cost measures the resources required to execute a query.


Main factors:


## 1. Disk Access Cost

Time required to read data from storage.


Most important factor.


---

## 2. CPU Cost

Time required for processing operations.


---

## 3. Memory Cost

Amount of memory used during execution.


---

## 4. Communication Cost

Important in distributed databases.


---

# Cost Estimation Example


Two possible plans:


Plan A:

100 disk accesses


Plan B:

500 disk accesses


Plan A is preferred.


---

# 6.6.2 Evaluation of Expression


Expression evaluation means executing relational operations of a query.


Common operations:


## Selection Operation

Finds records satisfying conditions.


Example:

```sql
WHERE Age > 20
```


---

## Projection Operation

Selects required columns.


Example:

```sql
SELECT Name
```


---

## Join Operation

Combines tables.


Example:

```sql
Student JOIN Department
```


---

# Query Evaluation Methods


## 1. Materialization

Intermediate results are stored temporarily.


Advantages:

- Simple method


Disadvantages:

- Requires extra storage


---

## 2. Pipelining

Results are passed directly to the next operation.


Advantages:

- Less storage
- Faster execution


---

# 6.6.3 Choice of Evaluation Plans


An evaluation plan describes how a query will be executed.


The optimizer selects the best plan.


Factors considered:

- Index availability
- Join order
- Algorithm selection
- Estimated cost


---

# Query Optimization Techniques


## 1. Selection Pushdown

Apply filters early.


Example:

Instead of:

Join all records then filter


Do:

Filter first, then join


---

## 2. Projection Pushdown

Remove unnecessary columns early.


---

## 3. Join Optimization

Choose efficient join order.


---

# Join Algorithms


## Nested Loop Join

Compares every record with every record.


Simple but slow.


---

## Sort-Merge Join

Sorts tables and merges matching records.


Efficient for large tables.


---

## Hash Join

Uses hashing for matching records.


Fast for equality joins.


---

# Unit VI Summary

Indexing improves database performance by creating efficient access paths to data. Structures like B+ trees, hashing, and bitmap indexes provide faster retrieval. Query processing converts SQL queries into execution plans, while query optimization selects the most efficient method. Proper indexing and optimization reduce cost and improve overall database performance.