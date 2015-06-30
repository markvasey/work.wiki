[Apache Kafka](http://kafka.apache.org/documentation.html)

* An open source message broker optimised for high scale and throughput. At LinkedIn one Kafka cluster has 350+ commodity machines, 8000 topics, 140,000 partitions, 278 billion messages per day
* For each topic, there is a partitioned log. Each partition is an ordered, immutable sequence of messages continually appended to – just like an oplog. Messages have a sequential id called the offset that identifies each message. Each partition is consumed by exactly one consumer.
* There is no acking of messages by consumers. Instead log retention is set to a configuration time, e.g. 2 weeks. Consumer tracks which offset it has read.
* High availability with replication so each partition is on, say, 3 machines. Uses leader/follower model (i.e. master/slave), opportunistically synchronous as long as followers don’t lag too far behind. If leader dies then cluster manager will failover to a follower during which partition is unavailable, takes roughly 1 minute.

[Apache Samza](http://samza.incubator.apache.org/learn/documentation/0.7.0/introduction/background.html)

* Builds on top of Kafka for messaging and Hadoop YARN for fault tolerance, resource management etc. Does stream processing, adding state management, aggregation over time, summaries etc.
* Intended to be used in cascades with Samza jobs streaming to other Samza jobs with Kafka in between. It provides durability, decoupling (no back pressure to producers from a slow job), scalability. Kafka is to Samza as HDFS is to Map Reduce.
* RocksDB used as embedded store within a Samza container (same JVM so no context switch). All writes go to RocksDB and also go to Kafka. If a machine dies, then YARN restarts job in another container on a different machine and Samza can recover quickly using Kafka as an oplog.
* There are plans for a workflow manager but quite young product so still working on lower level components.
* Biggest difference to Storm is data handling, Samza has embedded local state but Storm is all remote.

Used in implementation of tick store at AHL (part of MAN Group hedge fund)

* Needed to support GetTimeSeries() returning 4 million rows in under a second from Python for a quant/algo trading team. Existing tick databases (e.g. KDB) can charge per core so very expensive. AMQP can’t keep up with throughput. Kafka just log appends so constant time for writing.
* User will want all ticks for an instrument irrespective of how busy market is.
* Ingest 100,000 ticks per second, publish to Kafka partitioning by ticker symbol, then sample and time bucket then store in MongoDB. Application is just 10K lines of Java code. MongoDB storage is LZ4-compressed CArrays of doubles (i.e. avoid encode/decode to JSON) – can return 15 million rows per second in Java.
* Will go into more detail in a future STAC session.
