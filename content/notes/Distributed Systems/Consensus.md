Agreement in presence of failures
A very non-faulty systems agrees on a value and that value has been proposed by a process and the final decision of that non-faulty system is  the same everywhere.

Condition to be followed by distributed systems to achieve consensus. 
- Termination, Agreement, Validity, Integrity

Common Consensus algorithms
 - Paxos: single value consensus
 -  MultiPaxos: generalization total order broadcast
 - Raft, Viewstamped replication, Zab: FiFo

The idea:
Paxos, Raft etc assume partially synchronous crash recovery model because there is no consensus algorithm that is guaranteed to terminate with asynchronous crash-stop model
Clocks are used to detect timeouts/failures to ensure progress. Correctness doesn't depend on clocks.

### State Machine Replication
Every replica acts as SM (state machine).  The leader broad casts the operations that change its state in total order broad cast manner. The replica replicate the same operation in the same order and they end up in the same sate as the leader. Google Spanner, Raft, ZooKeeper and more work based on this. 

### Leader in Consensus
- Use a failure detection using timeout 
- Elect a new leader when leader crashes
- Prevent two leader at the same time
A single leader is elected per one term and a node can only vote once in a given term and terms are incremented after every election. A quorum of nodes is needed for an election.

How to check for two leaders during a split brain. For every decision the leader must first get acknowledgments from a quorum. 

#### Paxos
Paxos a consensus algorithm that is based on state machine replication and used to reach agreement in a group of nodes. With 2f+1 nodes it tolerates f failures. Nodes have three main roles, Proposers, Accepters, Learners. It conducts the consensus in two round phases Prepare/Promise -> Accept/Acknowledge. 

##### Phase 1a, Prepare
A proposer creates a prepare message with a unique identifier that must be greater than any other n that was used in previous prepare messages. And it sends this n value to quorum of acceptors (if it can't communicate with quorum of accepters it shouldn't initiate this phase). This message needn't contain the actual value. Only the identifier is enough. 
##### Phase 1b, Promise
The acceptors once they get the message they either send a promise indicating they will ignore future messages with lower identifier or they ignore this if this is lower than previous seen identifiers. Sending negative Acknowledgement helps optimization here

##### Phase 2a, Accept
During this phase the proposer associates a value with proposal number and sends this to the acceptors. This value can be either new value or learned from the promise messages of acceptors ( A value with higher id is chosen in this case). 
##### Phase 2b, Accepted
The acceptor accepts the value if it hasn't promised to accept proposal with identifier greater than n. Then sends an accepted message to the proposer and every learner. 

#### Raft
This is an algorithm that guarantees the strongest consistency possible and it is based on state machine replication. Time is divided into election terms and is always increases forward.

A leader sends heart beat and the election term it was elected in periodically, if a follower doesn't get this heart in a specified length of time, then it starts a new election by setting itself as a candidate. It increments the term, votes for itself and send request to other nodes. If it gets elected it becomes a leader and sends heartbeats. However if another process claimed to be the leader and has greater term the other candidate wins. If candidate gets majority votes it wins. If neither happens election is restarted. 
The leader is the only one that can make changes to the replica states, log is also replicated to followers. 

Formal requirement for consensus
- Processes produce the same output 
- every output value must be valid
- every process must eventually provide output

###  Byzantine Consensus. ? (check)
### Chain Replication
This is different from leader consensus. Nodes are arranged in a chain from head to tail and write are done on the head while reads are done the tail. Write are replicated to the tail from the head
![[Pasted image 20250607135739.png]]
![[Pasted image 20250607135834.png]]