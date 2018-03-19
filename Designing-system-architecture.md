Designing large websites (mscrap)
The basic principles that are considered when designing a distributed or large scale system and provide the basis for decisions, are described below.

### Availability
The uptime of a website is critical to business, reputation, functionality of many companies. For ecommerce websites, being unavailable means loss of revenues. 

Hence careful consideration of availability is important
- redundancy of key components (e.g extra application instance running as failover), 
- rapid recovery in events of partial system failure
- graceful degradation when problem occurs

### Performance
The speed of website affects usage, user satisfaction and even search engine rankings, hence affects revenue and retention. Hence its important to design a system optimised for fast responses and low latency.

### Reliability

A system needs to be reliable, such that a request for data will consistently return the same data. If the data is changed then the response should have new data. Users need confidence that the system will persist the records and can be relied for future retrieval.

### Scalability
Scalability can refer to many different things
- effort required to increase capacity to handle greater amounts of load or how easy is it to add more storage capacity
- how much additional traffic can it handle or how many more transactions can be processed

### Manageability
Designing a system that is easy to operate is another important consideration.

Things to consider for manageability are 
- the ease of diagnosing and understanding problems when they occur, 
- ease of making updates or modifications, 
- how simple the system is to operate. (i.e does it routinely operate without failure or exceptions?)

### Cost

Cost is an important factor. It is the total cost of ownership. 
It includes
- hardware and software costs
- deploy and maintain the system
- amount of developer time the system takes to build
- amount of operational effort required to run the system
- amount of training required

---
#### Tradeoff
These principles face tradeoffs when designing a system. A basic example: choosing to address capacity by simply adding more servers (scalability) can come at the price of manageability (you have to operate an additional server) and cost (the price of the servers).
---

### Faster data access

The whole point of system design is to provide users with faster data access even if the traffic varies in size.

**Proxies**

At a basic level, a proxy server is an intermediate piece of hardware/software that receives requests from clients and forwards them to the backend origin servers. 

Typically, proxies are used to filter requests, log requests, or sometimes transform requests (by adding/removing headers, encrypting/decrypting, or compression).

e.g Varnish

**Load balancer**

This component is used to distribute load across a set of nodes that are responsible for servicing requests.

Many algorithms can be used to distribute load, including picking a random node, round robin, or even selecting the node based on certain criteria, such as memory or CPU utilization.

Load balancers are an easy way to allow you to expand system capacity. Load balancers also helps to test the health of a node, such that if a node is unresponsive or over-loaded, it can be removed from the pool handling requests.

One of the challenges with load balancers is managing requests that depend on state, like user-session-specific data. This problem can be solved by using shared caches that will store session specific data.

Load balancers can be implemented as software or hardware appliances.

Software load balancers - HAProxy, Nginx, AWS Elastic loadbalancer (ELB)
Hardware load balancer - Cisco

**Cache**

Cache works on the principle :  recently requested data is likely to be requested again.

A cache is like short-term memory: it has a limited amount of space,  faster than the original data source and contains most recently accessed items.

e.g Memcached, Redis

**Queue**

If a server has to spend much time on a request, it is common to receive too many requests than the server can handle. Each request has to wait for other request to get processed.

A queue is used to solve this problem. When a client submits task requests to a queue they are no longer forced to wait for the results; instead they need only acknowledgement that the request was properly received. This acknowledgement can later serve as a reference for the results of the work when the client requires it.

e.g RabbitMQ, Redis

**Vertical scaling**

Adding more hardware (CPU/RAM/Storage/GPU) to existing machine to increase its capacity.
Limitation to how much CPU and RAM can be added.
The responsibility of server increases, as its hardware failure can affect the availability.
When taken offline for upgrade, service is affected.


**Horizontal scaling**

Adding a new machine to an existing cluster to increase capacity of entire cluster.
No limitation of number of hosts that can be added, but have to deal with challenges of distributed system.
Adding more servers means the need of an extra component to balance the load among them and need high degree of automation.


**CAP theorem**

The CAP theorem states that a distributed computer system cannot guarantee all of the following three properties at the same time: Consistency, Availability, Partition tolerance (tolerance to network failure between nodes)

In a distributed system, if a network failure occurs between 2 nodes, then one has to choose between consistency (returning a correct response) and availability (responding to each request no matter if its correct or not).



