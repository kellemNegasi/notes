Transaction: A group of operation that modify some data has exclusive access to it and all operation complete successfully or none does. Transactional systems include Healthcare, finance, cybersecurity, marketing.

Distributed transaction is not about majority vote, it is about atomicity all commit or no one does.
![[Pasted image 20250607155218.png]]

**ACID properties**
*Atomicity*: No partial failure, either all commit or roll back
*Consistency*: Application level invariants to be preserved, correctness
*Isolation*: Any transaction should have exclusive access to the resource it is operating on and no concurrent transaction should cause race conditions. 
*Durability*: Once committed there is no going back. In other words persistence.

Issues that can happen if Isolation is done:
*Dirty Write*: Overwriting previous update before it is committed
*Dirty Read*: When a transaction observes a write operation before it is committed.
*Fuzzy Read*: When a transaction reads two values for a given item in two reads. This happens when another transaction updates it between the two accesses. 
*Phantom Read*: This happens when a transaction reads a set of objects matching a specific condition, while another transaction modifies the objects that satisfy the same condition. 

*Isolation Levels*: The stronger the isolation level the more protection it offers against race conditions.
Serializability: Guards against all race conditions. It ensures that the execution of concurrent transaction is equivalent to some serial execution of those transactions.

![[Pasted image 20250607161604.png]]

#### Atomicity
All transactions either must succeed or fail without any effect on the data store. 
**Consensus vs Atomicity**
*Consensus*: Nodes propose a value and either of the proposed values are decided based on quorum of working nodes (failures are ok as long as quorum is satisfied)

*Atomicity*: Nodes vote on either to commit a given value or not. If any one node votes to abort, transaction is aborted. No crash allowed for transaction to be successful. In a way it is a *Uniform Consensus*.

**Two Phase commit protocol**:
*Phase 1a, Pre-Write*: Coordinator sends vote request
*Phase 1b*: Participant sends vote commit or vote abort
*Phase 2a*: After collecting all votes, if all are yes, It sends global commit request. If no it send global abort
*Phase 2b*: Each participant handles the received request accordingly.
![[Pasted image 20250607163105.png]]

*Linearizability* (Strong consistency): All operations behave as if they are executed on a single copy of the data although there are multiple replicas of the data.

Linearizability vs Serializability: 
Also check Linearizable vs non linearizable operations
![[Pasted image 20250607164904.png]]

Why?
![[Pasted image 20250607164921.png]]
Why?


**Durability**: Committed transaction must persist even in the event of power loss, hardware loss, or other unexpected errors. Logging and checkpoints. are some way to do it. 

*Consistent recovery state*: 
- Forward error recovery: find a new state from which the system can continue operation
- Backward error recovery: Bring back the system to previous error-free state
Every message that has been received is also shown to have been sent from the state of the sender. 
Recovery Line: The most recent consistent global checkpoint. 
![[Pasted image 20250607164948.png]]
*Coordinated Checkpointing*
A coordinator sends a multicast to do a checkpoint, participant stops all operation do checkpoints and report back. Then the coordinator notifies the checkpointing has been completed and they can continue. This can be considered for those processes that depend on the recovery of the coordinator. 

*Independent Checkpointing*
![[Pasted image 20250607165349.png]]

*Message Logging*
Instead of checkpointing every time (which is expensive), try to replay your communication behavior from the most recent checkpoint.

![[Pasted image 20250607165601.png]]