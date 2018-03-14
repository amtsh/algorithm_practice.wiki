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
