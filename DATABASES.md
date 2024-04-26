# NoSQL

## ACID

### Atomicity
Atomicity refers to the integrity of a database transaction, not just a component of it. If one part of a transaction does not work as intended, the other will fail aswell.

### Consistency
Consistency means that the database only has data which follow certain rules.

### Isolation
Isolation refers to the ability to concurrently process multiple transactions in a way that one does not affect the other. One transaction always happens first.

### Durability
Durability means that data is saved once a transaction is completed, even if a power outage or system failure occures.

## CAP Theorem

CAP stands for Consistency, Availability and Partition Tolerance. The concept suggests that a distributed system can only ensure two out of these three gurantees simultaneously - either Partition Tolerance and Availability, or Partition Tolerance and Consistency.

### Partition Tolerance
A partition in a distributed system arises when a communication breakdown between the leader and follower nodes prevents the leader from updating the follower. If a system demonstrates partition tolerance, it implies that it can persist in functioning despite network failures, thereby avoiding a total system collapse.

In the CAP theorem, partition tolerance is assumed as given.

### Consistency

Consistency refers to the uniformity of data between the leader and follower nodes.

### Availability

Availability signifies that every system request receives a response, regardless of system faults.

## MongoDB
MongoDB is a popular NoSQL document-oriented database that provides scalability, flexibility, and high performance for handling large volumes of unstructured data.

### Interview Questions

* What is MongoDB?

MongoDB is a NoSQL document-oriented database that stores data in JSON-like documents with dynamic schemas. It is designed to handle large volumes of unstructured data.

* What is a document in MongoDB?

A document in MongoDB is a set of key-value pairs stored in a BSON format in MongoDB. BSON is a binary representation of JSON.

* What is a collection in MongoDB?

A collection in MongoDB is a group of documents that share a similar structure. It is equivalent to a table in a relational database.

* What is a replica set in MongoDB?

A replica set in MongoDB is a group of MongoDB servers that store the same data to provide redundancy and high availability.

* What is sharding in MongoDB?

Sharding in MongoDB is a method of partitioning data across multiple servers to improve performance and scalability.

* What is indexing in MongoDB?

Indexing in MongoDB is the process of creating an index on a field in a collection to improve query performance.

* What are the different types of indexing in MongoDB?

MongoDB supports several types of indexing, including single field, compound, multi-key, text, and geospatial indexing.

* What is MapReduce in MongoDB?

MapReduce is a data processing technique in MongoDB that involves mapping data to a set of key-value pairs, reducing the values based on the keys, and aggregating the results.

* What is the aggregation pipeline in MongoDB?

The aggregation pipelin is a framework in MongoDB that allows for the processing of the data through various stages, including filtering, sorting, grouping, and transforming data.

* What is the difference between update and save in MongoDB?

The update method in MongoDB modifies existing documents, while the save method either updates an existing document or inserts a new document if one does not already exist.

* What is GridFS in MongoDB?

GridFS is a specification for storing and retrieving large files, such as images and videos, in MongoDB.

* What is the difference between a primary key and a secondary key in MongoDB?

A primary key in MongoDB is a unique identifier for a document, while a secondary key is used for indexing and querying data.

* How does MongoDB ensure data consistency?

MongoDB uses a two-phase commit protocol to ensure data consistency in distributed environments.

* How does MongoDB handle schema changes?

MongoDB allows for flexible schemas, and schema changes can be made without affecting existing data.

* How does MongoDB handle transactions?

MongoDB supports multi-document transactions that allow for atomicity, consistency, isolation, and durability (ACID) properties.

* What is the role of the mongod process in MongoDB?

The mongod process is the primary daemon process in MongoDB that manages data storage, indexing and access.

* What is the role of the mongo shell in MongoDB?

The mongo shell is a command-line interface that allows users to interact with MongoDB and perform administrative tasks.

* How does MongoDB handle security?

MongoDB provides several security features, including authentication, authorization, encryption, and auditing.

* What is the difference between a join and a lookup in MongoDB?

A join in MongoDB involves combining data from multiple collections, while a lookup involves retrieving related data from another collection.

* How does MongoDB handle data backup and recovery?

MongoDB provides several backup and recovery options, including hot backups, point-in-time recovery, and incremental backups.