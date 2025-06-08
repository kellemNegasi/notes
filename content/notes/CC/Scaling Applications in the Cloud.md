Questions that should be answered in this context: When to scale, what to scale, how frequently to scale, also consequences of scaling such as price, complexity and consistency.
#### Scaling Models: 
- Vertical Scaling (Scaling Up): Replace current node with more larger and powerful one. Can cause interruption and might frustrate users. 
- Horizontal Scaling (Scaling Out): Adding more nodes to achieve better performance
![[Pasted image 20250602143945.png]]
**Load Balancer**: An important component in scaling application in the cloud. It automatically distributes requests to multiple servers

**Types of Load Balancers** 
- By Layer:  
	- Network based load balancing e.g location based requests done by DNS and internet providers. 
	- Layer 3 load balancing is done based on ip addresses and ports.
	- Layer 4 Tcp based routing.
	- Application (Layer 7) based load balancing is done on the application often per session or per request basis. 
- By Behavior: 
	-  Adaptive: Routing based on the current load of a given server
	- None Adaptive: Doesn't take into account the current loads of servers. Routing are done based on random assignment, round robin etc. 
**Load Balancing Algorithms** 
Random: distributes load based on random assignments
Round Robin: Selects the next server based on circularly arranged server. it could be weighted or non weighted
Least Connection: assigns load to the server that is least loaded.
Least Response time: Prioritize fastest responding severs

![[Pasted image 20250602151216.png]]

Reverse proxy can even respond without even sending the request to a servers. E.g. if there endpoint is not available e.g deprecated endpoint etc.
Scaling vs Elasticity: Scaling doesn't happen automatically. Elasticity is when scaling is done automatic and most of the time hidden from the user.

Types of Traffic Patterns:
- On/Off: Testing environment, tax providing sites
- Fast Growth: Event, Popular Business 
- Variable: News Media/ Rapid Sales
- Consistent: HR or Accounting websites
![[Pasted image 20250602152026.png]]

![[Pasted image 20250602152331.png]]