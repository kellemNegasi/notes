Why is monitoring critical in distributed systems
- Complexity: multiple components and services
- Partial Failures: components fail independently. monitoring helps isolate and detect failed components. 
- Performance assurance: To make sure that throughput, latency and availability stays within acceptable limits
- Debugging and troubleshooting: Helps locate problems quickly
- Resource Management: tracks system resource usage and to avoid overloading or under utilization.
Monitoring, Logging, Tracing. 
### System Performance and Metrics
**Performance**: How efficiently a distributed system handles requests and process tasks
*Key Metrics*: Latency, Availability, Scalability, Resource Utilization

Types of Metrics: Resource metrics (Infrastructure level), Application Metrics(Service Level), Custom Business metrics(Domain specific)
Resource Metrics: cpu, disk, memory, network bandwidth
Application Level: request latency, error rate, request throughput, number of active connection. 
Business (Custom level): orders processed, payments processed, logins per hour, payment failures per hour etc. 

**Critical Metrics to Track**
- Latency (average p95, p99)
- Throughput
- Error rates 
- Availability (uptime in %)
- Resources saturation CPU and Memory
- Queue Length (request waiting to be processed)
This metrics directly affect user experience

Band Width vs Throughput --> Throughput is usually lower or equal to bandwidth
Latency -> One way latency vs RoundTrip latency
**Availability and Reliability**
Availability: Is the system up and ready to be used
Reliability: How much of the time is it correctly working. 

A system was down for 10 hours in one year of its service

$Availability = \frac{uptime}{(uptime+down time)}$

availability = 525600-600/(525600) = 99.89

Error rate =  Number of errors/total request

### Monitoring Methods and Techniques
- Metrics Monitoring: How is the system performing
- Log Monitoring: What events happened at specific moments
- Distributed Tracing: How does a given request travel through the weaves of the distributed systems components
- Event Monitoring: What important events (crashes, scaling, deployments) happened
This four types of monitoring enable in managing, diagnosing and observing a distributed system

**Observability** covers

Metrics, Logs, Trace, Events

### System Modeling

Why do we need to model a system
- To understand the behavior under different conditions
- To identify potential bottlenecks
- To analyze reliability and availability
- decision making for scaling, optimization and fault tolerance
*Modeling simplifies complex distributed systems into analyzable representations.*

System modeling is the process of creating simplified representation(models) of distributed system components in order to better understand, analyze, predict its behavior.

*Monitoring* -> An actual running system (Proactive)
*System modeling* -> on a representation of a system (hypothetical measurement, simulated results etc) - Reactive
Queueing models, Failure Models, WorkLoad Models, Network Models

*Queuing Models*
$\rho = \frac {\lambda}{\mu}$ 
$\lambda$ = arrival rate
$\mu$ = service rate
$\rho$ = utilization rate

e.g arrival rate = 20 requests per second service rate 25 requests per second, then utilization factor =0.8 (80%).

*Communication Models*
Reliable vs Unreliable Channels, Bounded vs Unbounded delays, Synchronous vs Asynchronous Systems. 

Common communication Models:
- Synchronous Models
- Asynchronous Models
- Partially synchronous models

