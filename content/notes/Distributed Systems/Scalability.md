### Scale on distributed systems
**When we say our system is scalable, how and why does it scale ?**
At least the following components should be considered.
1. Number of users and computation capacity (size scalability)
2. Maximum between distances (geographical scalability)
3. Number of adminisitrative domains (administrative scalability)

#### 1 Size Scalability
Root causes for centralized solutions: 
limited computational capacity by cpu
Limited storage capacity
Network limitations (user and the system)

Techniques for scaling
- Hide communication latencies. This means use asyc communication and have a separate handler for incoming requests although this doesn't fit all applications.
- Use Replicating and cashing: replicated file servers, mirrored web sites, web caches, file caches.
- Modularization: Explicit interfaces (No hidden coupling), Low coupling, Small interfaces, High cohesion. Modules allow us to answer what is the primary functionality, what other softwares does it actually use? about a system. 
![[Pasted image 20250607204234.png]]


Scalability:
Increasing capacity using the following ways
Scale up: use more powerful hardware
Scale out: use replicated multiple nodes. It can include Functional decomposition , Partitioning, and Duplication(more capacity with load balancers).

Partitioning can be done range partitioning or hash partitioning. 
*Range Partitioning*: partition data by range of keys that are sorted lexicographical order.
*Hash partitioning*: hash function is used to assign keys to partitions. 
**Distributed Hash Table (DHT)**
Data is distributed across multiple nodes where each node stores additional information to form a ring topology. 
![[Pasted image 20250607205337.png]]

#### System Performance
*Metric*: a numeric representation of information measures over a time interval and represented as a time series. 

White Box vs Black Box approaches.
Black Box: external observation; useful to detect symptoms of a failure.
White Box: require instrumentation through logs. for identifying root causes. 

**Server Performance**
- Response time: The it takes to react to human request. 
- Throughput: Operations per unit time. The number of operations completed from a computer system
- Availability: The fraction of time the system is up and usable (available)
- Reliability: The probability that a given system function correctly for a given of time
- Scalability: Ability to handle increasing load.
- Extensibility: The system can evolve easily to include new functionality. Can be augmented or extended. 
These things can be measured using approximation, simulation, analytic 

![[Pasted image 20250607211654.png]]

E.g 
During a 5-minute observation period, the
server processes 9,000 HTTP requests, each requiring an average of 15
milliseconds of CPU time.

T = 5 minute = 300 seconds
B = 9000 x 15ms = 135 seconds 
U = 135/300 = 45%

Another formula
![[Pasted image 20250607211913.png]]


![[Pasted image 20250607212003.png]]

Retry the Quiz

