Questions:

* How can u improve using if else

* How can u avoid creating the instance within if else

* Why is class doing lot of other work

* SOLID principles

* Design patterns

* Kafka uses which design pattern

* Can consumer read data from 2 partition

If you have... | Then... | Result
-- | -- | --
2 Partitions + 1 Consumer | Consumer takes both. | No Parallelism. (One thread does all).
2 Partitions + 2 Consumers | Each takes one. | True Parallelism. (Fast).
2 Partitions + 3 Consumers | 2 take one, 1 sits idle. | Waste of Resources.

* What config parameter is used for reading the data from beginning when system restarts

Value | What happens?
-- | --
earliest | Starts from the very first message available in the partition.
latest (Default) | Starts from the next message that arrives after the consumer starts.
none | Throws an exception if no offset is found for the consumer group.

* Explain how kafka works

* Difference between cassandra and couch-base

Feature | Apache Cassandra | Couchbase
-- | -- | --
Data Model | Wide-Column Store: Schema-flexible but requires predefined tables/columns. | Document Store: Schema-less JSON documents.
Primary Use Case | Massive write-heavy data, Time-series, IoT, Logging. | High-performance Web/Mobile apps, Session storage, Caching.
Architecture | Masterless (P2P): All nodes are equal; no single point of failure. | Master-Slave (vBuckets): Uses automated failover for partitioned data.
Query Language | CQL (SQL-like but limited). No JOINS, no Aggregations. | N1QL (Full SQL for JSON). Supports JOINS and sub-queries.
Read/Write Path | Optimized for Writes (LSM Tree). Writes are never blocked. | Optimized for Reads (Memory-first). Built-in managed cache.
Consistency | Tunable: You choose (One, Quorum, All) per query. | Strongly Consistent for single documents by default.
Indexing | Secondary indexes are weak; requires "Query-first" data modeling. | Powerful Global Secondary Indexes (GSI) and Full-Text Search.
Scaling | Linear Scaling: Add nodes to increase capacity equally. | Multi-Dimensional Scaling: Assign specific services (Query, Data, Index) to specific nodes.
Replication | Multi-DC (Data Center) replication is a core strength. | XDCR (Cross-Datacenter Replication) available but more complex.
Transactions | Lightweight Transactions (LWT) using Paxos (High latency). | Supports ACID transactions across multiple documents.

* Why cassandra is used in ur system

* Code review should be clear and direct

* Type of code smells https://refactoring.guru/refactoring/smells

* How can u avoid the build failure in jenkins and ensure it works in local for sonar

* Clean code principles

https://gist.github.com/wojteklu/73c6914cc446146b8b533c0988cf8d29