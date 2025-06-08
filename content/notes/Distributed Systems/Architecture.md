Determines the organization of a distributed system:
- Interaction and behavior
1. Software architecture: logical organization interaction of software components
2. System Architecture: Instantiation of software architecture on real machines

### System Architectures
- Centralized
- Decentralized
- Hybrid

Stateful vs Stateless system components: 
- Stateless: don't record accurate information after a client completes a request i.e file opening, client information, cache related info etc
- Stateful: record status of clients and requests. Their performance is extremely high. Primary way of stateful web, HTTP cookies. 
Issues addressed by architectural design
- Gross decomposition of system into interaction components, mostly hierarchical.
- Emergent system properties: performance throughput, latencies, security, scalability, reliability, fault tolerance.
- Rationale: relates requirement and implementation 
- Guides for future augmentation and maintenance. 

**Architectural Styles**
- ***Layered Architectures***: TCP suite. In this style requests flow down, results flow up.  In networking
- ***Object Based Architectures:*** E.g RPC. Components are objects and they are connected through procedure calls. 
![[Pasted image 20250607195652.png]]

- ***Data/Resource based architectures***: e.g REST. This style views distributed system as a collection of resources managed by the components. They are accessed/modified (Add, updated, removed, retrieved) using well defined self described messages. After the execution of an operation, that component forgets everything
- ***Event Based Architectures***: Publish/Subscribe, Produce/Consume
- ***Modern Architectures***: micro service/ server less.
Multi tiered Architecture: three tiers, user interface, application server and database server. 
![[Pasted image 20250607200450.png]]


***Event Based Architecture***
Components communicate through propagation of events. Events potentially can carry data. Publishers publish data and only processes that subscribes to those publishers can see it. It introduces loos coupling and referential decoupling meaning components need not refer to each other. 
![[Pasted image 20250607201208.png]]

***Modern Architectures***
Microservices: Splitting large service into smaller services. 
Design patterns: 
- Database per service pattern: every service has its own database. 
- API Gateway: Hide internal API and only expose public one that as a proxy. routing, composition, translation.
- CQRS (Command Query Responsibility Segregation): decouples the reads and writes responsibilities. 

***MiddleWare***
![[Pasted image 20250607201910.png]]


Note: Retry the quiz