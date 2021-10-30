# Introduction

## CAP Theorem

[source](https://docs.microsoft.com/dotnet/architecture/cloud-native/relational-vs-nosql-data)

CAP Theorem states that out of the three properties only two can be guaranteed.  This means that in the case of a partition failure e.g. network failure, a distributed data store must decide on one option:
    - maintain consistency at the cost of availability
    - maintain availability at the cost of consistency

![cap-theorem](.images/database-theory/cap-theorem.png)

### Consistency

- waiting for all nodes to be consistent before returning data
- means data will always be current

### Availability

- every node returns an immediate response
- but data may be stale

### Partition

- guarantees the system continues to operate even if it has lost connection to other nodes

## Database types

There are generally three database types:

- Relational
- NoSQL
- NewSQL

### Relational

Relational databases favour consistency and availability and typically scales vertically.

Relational database management systems (RDBMS) can replicate out databases to secondary databases.

- primary is write operations
- secondary can have read operations which reduces load on the primary

The moment we add partition tolerance - sharding - we introduce overheads like connectivity.  Latency on write or inability to write will cause a write failure

### NoSQL

NoSQL databases favour availability and partition tolerance and typically scales horizontally.

Data stored in a NoSQL database will be eventual consistency and highly available.  Clients may write to any node and the architecture lowers dependency on any one node which makes it resilient to failures

### NewSQL

NewSQL extends RDBMS with the horizontal scaling and performance of NoSQL

Examples of this are:

- cockroach db
- tidb
- yugabytedb
- Vitessdb

### Further reading

[source](http://www.cs.umd.edu/%7Eabadi/papers/abadi-pacelc.pdf)
