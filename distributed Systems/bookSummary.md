[Designing Distributed Systems, 2nd Edition](https://learning.oreilly.com/library/view/designing-distributed-systems/9781098156343/)

needs for DS increased with the grow of transaction and requests we have and consumer we serve  

> Object is the core of object oriented programming and ensure reusability and is the base block for it  
> containerized building blocks are the basis for building resuable components and patterns  

**motivation behined DS**  
in the early of 2000s, the increase of using the internet and data centers. and the spread of using low-cost commodity computer together in the network rise the need for using Distributed system design  

- limitation
  - cost __ desiging DS is vert complicated to design, also debuging and corect the state of the machine need a higher skill then managing singe machine  
- come over
  - using container, container image and container orchestrator is basis block for reliable DS. like toolkit to build more reliable and effecient system

>**Donald Knuth’s collection, The Art of Computer Programming (Addison-Wesley Professional)** contain algorithms not designed for any specific computer, but rather to educate the reader on the algorithms themselves. These algorithms then could be adapted to the specific architecture of the machine being used or the specific problem that the reader was solving.  

**latency**  
need to consider the 90th and 99th percenttile, to avoid having skewed with the large number of requests  

**at least once | at most once delivery (delivery semantics)**  
we have there cases the request can fail in  

1. the request gets lost
2. the server crashes while processing
3. the response gets lost

and as the sender can't distinguish between the three types, so the two delivery semantic handle the request delivery for retries  

- at least once delivery __ there is a guarntee that the request or the message will never be lost
  - the sender will retry sending the request until it receives and explicit acknowledgment
  - system relies on idempotency __ means performing the the action many time will have the same result like x = 5
  - zero data lost
- at most once delivery __ guarntee that the action will never be duplicated or execuated more than once
  - sender send the request exactly once. if there is an error the sender handle it without retrying
  - this important for non idempotent operation where duplication is catastrophic, shuch as many deduction
  - zero duplication

**relational integrity**  
as delivery semantics become so important due to is affect the data, relational integrity is equal to it in context of DS it refers to integrity or accuracy of data

- maintaining relational integrity requires carefully synchorizing
- relation ssql db ensure the integrity between data while the no sql db relax this relation rules for speed and performance

**data consistency**  
if you have system which need to replicate the write data to all the exising data center this will affect the performance because for each success write you have to get acknowledge from all available nodes __ this called **strongly consistance**  

instead of this approach we may depend on at least one success acknowledage then the rest of data replication will be in background service this called **eventually consistance**  


**CAP** is the trade-offs between consistency, availability and partition tolerance

- there is no system can guarantee all three attributes

C - Consistency (Strong Consistency): Every time a user reads data from the system, they are guaranteed to get the absolute most recent write, or they will get an error. All servers across the world instantly see the same data.  

A - Availability: Every request sent to a working server gets a successful, non-error response—even if the data returned is slightly outdated or "stale." The system never rejects a user just because it's unsure if the data is fresh.  

P - Partition Tolerance: The system continues to function even when the network breaks down, drops packets, or loses the connection between servers (a "network partition").  

CP Systems (Consistency + Partition Tolerance): If the network splits, the system decides it is safer to return an error or time out rather than serve old data. It sacrifices Availability to keep data perfectly accurate (crucial for things like bank balances or ticket booking).  

AP Systems (Availability + Partition Tolerance): If the network splits, the servers keep responding to users anyway. It sacrifices Consistency, meaning a user might temporarily see older data until the network heals and the servers sync back up (often used for social media feeds or streaming platforms).  

**Kubernetes system** for orchestrating deployments of containerized applications.  

- Health Checks __ it's important for the orchestrator to understand the health pieces of the DS, there is two notions for it  

1. the simplest one it the application is alive
2. readiness which indicate that the applicaiton is ready to be used

> alive and readiness may seems the same but in many cases the node may be alive but not ready  

____

## ch 3. the sidecare pattern

it's a single node pattern made up of two containers. the first is the application container which contain the core logic, in addition to this applicaiton container there is a sidecar container. role is to augment and improve the application container
_they shared the some resources_ and contain in an atomic container group such as `pod` in kubernetes  

**exmple**  
if company developed an old application years ago and in this time the comany doesn't care about the security, and it work over http then the company decided to use https for security reasons, but the source code is not compatible with this update.  

>solution applied with sidecar pattern, where the old application can run in localhost container, then add nginx sidecar container which lives in the same network namespace and can access the application in this case `nginx` will serve the requests as proxy server  

_also proxying traffic is not the only use for the sidecar pattern another example is_  

> **configuration synchronization** 
when building an application which depend on configuration which can be obtain using cloud api  

again the sidecar pattern come agin, as two container in the same pod one for the application and the other for configuration manager where they shared .....   

**topz container and modularitiy**  
topz provide a modularity for the application  

**ambassadors**  
example if we have large data stored in machine and is used accross all services and we need to split over different volume __ **shards**  

in this case if you add load balancer to distribute the traffic over the shards this distributed load balancer will called distributed ambassador as a service  

> contains all the needed logic to route requests to the appropiate storage shard _shared ambassador proxy_  
needs :- is to apply the separation of concerns between the application container and storage data shards  
> meanwhile this ambassador can be used between many different application  

Example implemeting sharded redis :-  

where you will run replica of redis server, also add dns name for each one  

**service discovery and configuraiton**  

> building protable application, application need to know how to introspect its eveirment and find the appropriate mysql service to connect and services which discover and linking called service broker 

![alt text](image.png)