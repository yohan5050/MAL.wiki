```
Use case: Data as a Service
https://www.mongodb.com/initiatives/data-as-a-service

Challenges: 
The keys to success in the digital age are how quickly you can build innovative applications, scale them, and gain insights from the data they generate – but legacy systems hold you back.

Solution:
Data as a Service 를 빠르게 전달하는 방법: ODL (Operational Data Layer) 를 만드는 것
그림: https://www.mongodb.com/collateral/implementing-an-operational-data-layer
* legacy system: 낡은 시스템 

ODL 의 구조
	- Document Data Model
	- Distributed System Architecture
	- On-premise (우리같은 경우) or Cloud
	
ODL 을 포함한 ecosystem 
	1. Producer: 데이터를 생산
		a. ETL (Extract Transform Load): Batch data 를 extract 한다
		b. CDC (Change Data Capture): Real time data 를 extract 하고 ETL 에 반영
		c. ETL 에서는 ODL 에 batch data load + delta (CDC 에서 온) data load
	2. ODL 에서 데이터 관리
	3. Consumer: 데이터를 소비
		a. Data Access API 를 통해서 데이터를 얻을 수 있음.
	
핵심: 배치 데이터를 정제/추출하는 모듈, 실시간 데이터를 수집하는 모듈, data access 를 할 수 있는 api 제공

결국, Data as a Service 의 목적
	1) Improve availability/ accessibility
	2) Fast software service release 


MongoDB Architecture Guide: https://www.mongodb.com/collateral/mongodb-architecture-guide
MongoDB 에 대한 간단한 개념 (자료형, 장점, 관련된 tool (compass, atlas 등) 소개 
MongoDB production guide: https://docs.mongodb.com/manual/administration/production-notes/#architecture


```


```
주의!

Nfs (network file system) 을 사용하는 경우에는 아래와 같은 가이드를 따라야 함.

Remote Filesystems
With the WiredTiger storage engine, WiredTiger objects may be stored on remote file systems if the remote file system conforms to ISO/IEC 9945-1:1996 (POSIX.1). Because remote file systems are often slower than local file systems, using a remote file system for storage may degrade performance.

If you decide to use NFS, add the following NFS options to your /etc/fstab file: bg, nolock, and noatime.

일단, mongodb 에서는 NFS 가 아닌 local file system 을 사용하는 것을 권하고 있는데,
부득이한 경우에는 아래와 같이 설정을 하라고 함.

If you decide to use NFS, add the following NFS options to your /etc/fstab file: bg, nolock, ａnd noatime.

출처: https://docs.mongodb.com/manual/administration/production-notes/

```

```
MongoDB cluster 를 구축하는 방법: https://www.linode.com/docs/databases/mongodb/build-database-clusters-with-mongodb/

config server : meta data 저장, config setting 저장, 실제로는 적어도 linode 에 3개의 config replica 를 저장한다 
Router server : mongos 데몬이 client application 과 cluster shard 간 interface 역할을 함. Query router 라고 보면 됨.
원래는 application server 에 하나씩 mongos 데몬이 떠있어야 한다. 
Shard server: database server. 실제 데이터가 저장되어있음.
Replica set: 하나의 서버가 죽으면(downtime) 다른 서버에서 데이터를 가져올 수 있도록 데이터를 복사해둠. 

Admin user 를 만들어서 보안 관리를 한다 
Config server, router server, shard server 를 세팅한다 
샤딩을 enable 함. 
샤딩도 방법이 여러가지가 있음 (range based sharding, hash based sharding) 
샤딩도 level에 따라 다름. (database level, collection level)
	- Database level sharding 은 db 를 여러 shard 에 분산, 하지만 collection 이 깨지진 않음
	- Collection level sharding 은 하나의 collection 을 분산 저장한다. 
----

Sharding 에 대해서: https://docs.mongodb.com/manual/sharding/

정의: a method for distributing data across multiple machines. 
필요한 이유: a single server 의 capacity (CPU, I/O, RAM 등) 가 충분하지 않음. (해결 방법: scale up vs scale out)
Scale out 의 단점: complexity in infrastructure and maintenance of the deployment 

https://medium.com/@jeeyoungk/how-sharding-works-b4dec46b3f6
Scale up (Vertical partitioning) : application level에서 어떤 db 에 넣어야겠다고 지정해서 넣어줌
Scale out (Horizontal partitioning : database level 에서 어떤 db 에 넣어야겠다고 지정

Scale out 의 문제점
	1) Cross partition operations: 여러 개의 DB에서 데이터를 가져와서 합치는 문제 
	2) Hotspots: uneven distribution of data and operations
	3) Programming and operational complexity 를 높임. 
	
Sharding 전략
	- Algorithm sharding: partition key -> database id (간단한 sharding function: hash % num_db)
		○ Payload 나 space utilization 은 고려하지 않음. 
		○ Resharding은 sharding function 을 업데이트하고 데이터를 옮겨야 하는 cost가 발생. 
		○ 따라서 처음에 sharding function 을 잘 고르는 것이 중요
		a. Memcached가 하나의 해결이 될 수 있음
	1) Dynamic sharding: a separate locator service tracks the partitions amongst the nodes.
		○ 외부 locator service determines the location of entries 
		○ Locator service 가 Cardinality (들어갈 수 있는 값의 범위) 가 낮은 경우에는 개별 key 마다 할당할 수 있음. 
		○ Locator service 가 Cardinality 가 높은 경우에는 key 의 범위를 관리할 수 있음. 
		○ Range based partition key 는 range query 에 유용, Quey without partition key 는 전수조사 해야함. 
		○ Dynmaic sharding 은 non uniform distributed data 에 강하다 
		○ Locator service 가 single point failure 에 취약하기 때문에 다양한 시스템에서 high consistency solution 을 사용함.
		○ 그 예로, synchronous replication 과 consensus algorithm 이 사용됨. 
		○ 대표적으로 HDFS 의 name node, Mongo DB 의 config server 가 locator service 의 역할을 함.
	- Entity group: 관련 있는 entity 를 같은 partition 에 넣는 것 (entity == table) 
		○ RDB 의 approach
			§ 같은 physical shard 안에서 query 를 하는 것이 유리
			§ 하나의 shard 안에서 stronger consistency semantics 를 달성할 수 있음. (can be achieved)
			§ 다양한 결과 표현을 위해서 join, index, transaction 을 사용 
			§ 일반적인 web application 에서는 data 는 user별로 나눠져있음(Youtube Vitess, Tumblr Jetpants).
			https://miro.medium.com/max/1788/1*o5Tv6C2bMdBn8U7Lcq3PDw.png
		○  Multiple partition 에 걸친 query 는 consistency 가 loose 함. Duplicate data 가 나올 수 있음 
	- Hierarchical keys & column-oriented databases
		○ DB 의 rows 를 묶어서 또다른 key 를 만듦. 이 primary key 는 (row key, column key) 로 구성되어있음 
		○ Single partition 에서의 range query 에 유리함 
		○ 2000s 에 많이 사용됨. Time series data 에 유용하게 사용됨. 
		○ 대표적으로 Google BigTable, Apache Hbase, Cassandra 등이 채택
	- Understanding pitfall
		○ 가장 중요한 assumption: logical shard must fit in a single node. A logical shard is an atomic unit of storage and cannot
span across multiple nodes.
		○ 이런 경우에는 효율적으로 분산할 수 없는 문제가 발생하고, complexity 가 발생한다. 
		○ 많은 db 들은 유저별로 shard 를 구분하는데, 한 power user 가 많은 양의 데이터를 가지고 있는 경우 여러 개의 partition에
나눠야 하는 문제가 발생한다. 이 문제는 위에서 얘기한 logical shard in a single node 의 가정을 파괴하기 때문에 매우 어렵다
		○ 예를 들어 새로운 데이터가 들어왔을 때 가장 최신의 partition (last range, latest range)이 insert 를 받게 된다. 
MongoDB 나 Hbase Google Datastore 도 이 문제를 이유로 write throughput 이 감소하게 된다 
		○ 많은 수의 locator 를 가지는 것은 비효율적이다. 


Read performance 가 많이 발생할 때 cache 와 replica 기능을 사용할 수 있음. 

---

MongoDB Cluster 구성
https://docs.mongodb.com/manual/_images/sharded-cluster-production-architecture.bakedsvg.svg

MongoDB 에서는 collection level sharding 을 사용한다.
Shard key: shard  server 에 걸쳐서 collection의 document 를 저장하는데 사용이 됨. Index 역할을 한다. 
Shard key 는 설정할 때 정하면, 그 이후에 변경할 수 없음. 
모든 document 에 key 가 하나씩 존재함. 

Shard key 를 생성하는 법: https://docs.mongodb.com/manual/core/sharding-shard-key/
Shard key 는 documentation 을 shard 전체에 분산(distribute)하는 역할을 한다. Single indexed field 일수도 있고, indexed compound field 일 수도 있다. 
Data가 들어오면 mongodb partitions data in the collection using ranges of shard key values. Each range defines a non-overlapping range of shard key values and is associated with a chunk. Chunk 끼리는 중복(overlap)되지 않는 key range 를 가짐. 
https://docs.mongodb.com/manual/_images/sharding-range-based.bakedsvg.svg
그 다음 mongodb 는 이 chunk 들을 shard 에 분산저장을 한다. Shard key 가 여기서 chunk distribution 의 효율성을 결정하는 핵심이 됨.

Collection 에서 _id 는 shard key 가 아님. Shard 전역에 고유성을 보장하는 것이 아니라 shard 안에서의 고유성을 보장하기 위함.


---- 

MongoDB 에서 Map Reduce 를 사용하는 것은 Hadoop 에 비해서 현저히 느림. (이전에 naver d2 사례 비교에서도 볼 수 있음) 
(https://www.researchgate.net/post/Why_is_map-reduce_discouraged_in_MongoDB)
이유: javascript 엔진인 spider monkey 때문이라고 한다. (내 의견: synchronous 라고 봤음) 
Mongodb 에서 map reduce 를 쓰려는 생각은, SQL 처럼 데이터에 대해서 aggregating 기능을 mongodb 에서도 mimic 하려고 하기 때문임. 

MongoDB vs Hadoop
MongoDB 를 적절하게 사용할 수 있는 사례: low latency real time data 
Hadoop을 적절하게 사용할 수 있는 사례: batch, long-running analytics


MongoDB 의 Map Reduce에 대해서: https://www.quora.com/Is-MapReduce-good-for-aggregation-in-MongoDB
MongoDB 에서는 Aggregation 기능과 Map Reduce를 제공함. 
Map Reduce 는 MongoDB 에서 제공하는 하나의 aggregation 방법이고, Aggregation Pipeline 이라고 존재함.  (better performance and coherent interface) 

MongoDB 의 aggregation 이란? https://zest133.tistory.com/entry/mongodb-aggregation1
특정 데이터의 통계를 뽑을 때 많이 사용됨. Map reduce 는 통계의 추이를 뽑을 때 사용되고 (?) aggregation은 양이 적고 휘발성인 
통계를 뽑을 때 주로 사용됨.

RDBMS 와 AGGREGATE 비교: https://hongtaey.tistory.com/57

Aggregation 잘 쓰는 법: 
https://jaehun2841.github.io/2019/02/24/2019-02-24-mongodb-2/#aggregation-pipeline
https://www.fun-coding.org/mongodb_advanced1.html


MongoDB + Hadoop (official video): https://www.mongodb.com/presentations/mongodb-and-hadoop-driving-business-insights
MongoDB Big Data (official white paper): https://www.mongodb.com/big-data-explained

결국은 hadoop 과 mongoDB 둘 다 목적에 따라서 사용하는 것이 좋다는 결론. 
Hadoop은 batch processing, sophisticated data analytics 에 사용,

MongoDB 는 raw data 를 저장하고, real time data를 처리하는데 사용하면 좋다. 
```