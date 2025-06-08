Aim: 
1. To evaluate and select the most suitable consistency model based on application requirements
2. To identify the type of consistency enforced by a distributed application

A consistency model is a contract/agreement between processes and a data store. It specifies that if the processes adhere to certain rules the data store will work correctly. Replicating data causes consistency problems which should be addressed accordingly. Efficient solutions can be achieved by loosening the consistency requirements.
CAP theorem:
Consistency, Availability and Partition tolerance. One can only pick two out of these three. It is not possible to satisfy all of them at once. In practice the real choice is between availability and strong consistency as network faults are given and unavoidable. 

- **C aka Strong Consistency**:  specifies that every read receives the latest write or an error
- **A -> Availability**: Every read must return a data regardless of its staleness or 
- **P -> Partition Tolerance**: The system must continue to function despite network failures and cluster partitions. 
![[Pasted image 20250605233637.png]]
![[Pasted image 20250605233658.png]]

There are different categories of consistency models. Each category has three types:
- Data centric: Focuses on the consistency of data across replicas
- Group Operation: For concurrent operation. Multiple nodes as a group
- Client Centric: This is focused on what an individual client sees. This is useful on week connectivity

### Data Centric Consistency Models
- sequential consistency (Order matters): Operations appear the same to all users but some delays can happen. Allows some flexibility on P while maintaining the order (C). E.g social media posts.
- Eventual Consistency: It is fast but it is know for temporary inconsistencies. data eventually synchronizes but some read might return stale data. Lower consistency and higher Availability.
- Strong Consistency: Every read must return the most return update(write). This is slow but guarantees to be the most consistent. Lower availability but higher consistency. 

**Consistent Ordering of Operations:**
Replicas need to agree on the global ordering of events. There are different models.
- Strict Consistency: Any read on a data should return  the most recent write on the data. This is ideal model but impossible to implement. It also implicitly assumes absolute global time
![[Pasted image 20250606002954.png]]
- Sequential Consistency: The read and write order are the same as if those operations were made sequentially. The result of the executions are the same, meaning the order operations appear in the same order in all process. 
	![[Pasted image 20250606004050.png]]
- Causal Consistency: Writes that are causally related must be seen by all processes in the same order. Concurrent writes my be seen in a different order on a different machines.  This means weakening sequential consistency by separating causally related events and concurrent events.  
![[Pasted image 20250606012837.png]]

Question which data item shows causal consistency
![[Pasted image 20250606020324.png]]

### Grouping Operations
Access to locks sequential, No access to a lock is allowed to be performed until previous writes completed every where. No data access is allowed until previous accesses to locks have been performed. 

Consistency models enforced with synchronization varaibles:
#### Weak Consistency
Shared data is considered to be consistent after synchronization is done. 
#### Release Consistency
Shared data are made consistent when a critical region is exited
#### Entry Consistency
Shared data in a critical region are made consistent when entering the critical region

### Client Centric Consistency
Client centric consistency provides guarantees for *a single client* concerning the consistency of access to the data store by that client. No guarantees regarding the consistency of concurrent access are given for other clients .
Ws(X_i , X_j) xj follows xi. Ws(X_i | X_j) we don't which follows which. 

#### Monotonic Reads
If a read on a data item returns x by a given process, any successive reads return x or more recent values. In short it guarantees that it will not return older value than x. 
![[Pasted image 20250607003918.png]]
W_2(X1, X2) means updating to the value of x_2 following x_1. part a provides monotonic reads while b doesn't.

#### Monotonic Writes
A monotonic write consistent store guarantees the following:
	A write operation by a process is propagated to other replicas before any other successive writes by the same process. 
![[Pasted image 20250607005331.png]]

#### Read Your Writes:
A given data store is called read you writes consistent if the following holds:
	The effect of writing on a data item x is then seen by a successive read by the same process.
![[Pasted image 20250607010543.png]]

#### Write follows Read
A data store is called Write follows Read consistent if the following  holds:
A write operation on a data item x by a process following a previous read on the same data item is guaranteed to take place on the same or more recent value of x that was read. 

Basically the write operation done is guaranteed to be applied on the value that was obtained by preceding read operation or more newer than that value that was read.

![[Pasted image 20250607011601.png]]
In part a process P2 reads x1 from L1 store. then that value is updated to x2 by process P3 in L2. This means this value was propagated to L2. Then the process P2 that read x1 before takes the updated value of X2 and updates it to X3. This is called write follows read because the process P2 did a write operation on the updated value it read because we know that x2 follows x1. The section that says  "same or *more recent* value of x that was read" is respected here. 

Part b isn't a write follow read consistent because there is concurrent read by P3 and also P2 is doing the same concurrent writes. So it will update on a value that didn't read before. 

## Consistency Protocols

Consistency protocol describes an implementation a specific consistency model. 
- Primary based an Qurom based (used partially for linearizability)
	- Data Centric model  -> data centric protocols
- Version vectors (for handling divergent states -> for eventual consistency)
- Paxos and Raft (Strong consistency for ensuring agreement)

### Primary based protocols
Each data item x in a data store has an associated primary which is responsible for coordinating write operation on x. 

#### Primary Back Up
A single leader handles all writes and followers replicate the leader.
#### Remote Write 
In this protocol a primary is fixed in a remote server. Read operations are done from local replica. Write operations are forwarded to the leader. a write operation could be blocking or non blocking. If blocking the process that initiated the write operation can blocked for a long time and can know for sure the write operation has been performed by other replicas and can see the effect its recent updates. In none blocking, this is not the case in none blocking. In this protocol all processes see the write operations in the same order.

![[Pasted image 20250607013841.png]]
#### Local Write 
The primary (leader) is assigned per data partition(sharded system). Writes are happened locally. Local write protocol distributes leadership accros multiple primaries. Non blocking protocol is needed to propagate locally performed update to other replicas.
![[Pasted image 20250607014241.png]]


### Continuous Consistency
How do we ensure replicas remain consistent? 
Metrics for consistency and their implementation
Three continuous consistency ranges.
- Numerical deviations
- Staleness deviations
- Ordering deviations
#### Measuring continuous Consistency
Deviation in numerical values, absolute vs relative deviations
Deviations in staleness related to the last time a replica was updated
Deviations in ordering of update operations: these ordering are allowed to be different as long as they remain under a given threshold. 
##### Conit (Consistency unit)

![[Pasted image 20250607015752.png]]

A has three tentative updates that are not committed yet. These are <8,A>,<9,A>,<10,A>. So we way A has order deviations of 3 and B has order deviations of 1. The lates logical clock of A is 11. Since the last time stamp received from B is 5, the local vector clock at is is now (11,5). A hasn't seen the operations of (6,B) and (7,B) at B with total value of 70+412=482. This is numerical deviation and is put as (2, 482. similarly B has 686 i.e (3, 686), 3 is for the three operations in A that has not been seen by B yet.

![[Pasted image 20250607020427.png]]