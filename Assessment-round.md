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

* Why cassandra is used in ur system

* Code review should be clear and direct

* Type of code smells https://refactoring.guru/refactoring/smells

* How can u avoid the build failure in jenkins and ensure it works in local for sonar

* Clean code principles

https://gist.github.com/wojteklu/73c6914cc446146b8b533c0988cf8d29