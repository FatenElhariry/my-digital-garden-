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

>They can encapsulate complex logic that is necessary for scale or reliability, such as sharding, and provide a simplified interface which makes such a complex system easy to use. For platform engineers, ambassadors can be an important tool in constructing a powerful platform that is easy to use.  

هى السيرفس اللى بنوكل ليها جزء من الابلكيشن تكون مسؤوله عنه زي انها تتعامل مع الداتابيز لو في اكتر من shard

ambassadors can alter and broker how an application container communicates with the external world.
___

# ch 05

## adaptor

like monitoring tools which need to configured with different services to discover the monitoring behaviour of the systems  

example:- [prometheus](https://prometheus.io/) is a monitoring aggregrator , which collects metrics and aggregates them into a single time-series database. On top of this database, Prometheus provides visualization and query language for introspecting the collected metrics. To collect metrics from a variety of different systems  

> for exmaple redis mintoring format is not matched with prometheus here the need for adaptor pattern appear where we need to add exporter to adapt the mintor 

![adding redis container and exporter](image-1.png)

also we have different uages in case of logging adaptor where normalize log metrics into a standard set of events. Many different applications have different output formats, but you can use a standard logging tool deployed as an adapter to normalize them all to a consistent format.  

Example:-  
`fluentd` is one of the more popular open source logging agents available. One of its major features is a rich set of community-supported plug-ins that enable a great deal of flexibility in monitoring a variety of applications.

> common usage in this domain is redis where for display the queries run in redis you need to run command `showlog` from the redis server. in this context we may use the adaptor pattern with `fluent-plugin-redis-slowlog` to display the log  

> also may used in context of apache storm to view the log, where it contains restful api which it's useful but has some limitations, so we can use the adaptor pattern with `fluent-plugin-storm`  

>adding health check to existing application container such as database container (mysql) need to add rich health check, do we need to update the exising container no we may add adaptor container for this task

**Summary**  
Sometimes the world isn’t perfectly aligned. The components that we need to use to build our systems can have different interfaces or different protocols for interactions like logging, monitoring, and RPCs. Adapters can be a critical tool to add consistency to our systems, enabling them to share a consistent protocol and way of connecting. Using an adapter is often significantly easier than trying to change the upstream project.

___
all of the above pattern used for single machine, here we will discussed the mutinode pattern where the most used case for it is the microservice  

**downside of microservice**  

- become more loosely cooupled, where hte debugging become more difficult
- has muti-method of communication (synch, asynch, message passing)

___

## relicated load balanced services

in this example each server will be identical to every server, and all are capable of supporting traffic from any client  

> The pattern consists of a scalable number of servers with a load balancer in front of them. The load balancer is typically either completely round-robin or uses some form of session stickiness.  

### stateless services

are ones that don’t require saved state to operate correctly.  

**Examples :-**  static content servers and complex middleware systems that receive and aggregate responses from numerous different backend systems.  

_consider trying to deliver a three-nines (99.9% availability). In a three-nines service, you get 1.4 minutes of downtime per day (24 × 60 × 0.001)_  

 Kubernetes container orchestrator  

**session tracking** is performed by hashing the source and destination IP addresses and using that key to identify the server that should service the requests. So long as the source and destination IP addresses remain constant, all requests are sent to the same replica.  


IP-based session tracking works within a cluster (internal IPs) but generally doesn’t work well with external IP addresses because of network address translation (NAT).  

**The caching proxy** is simply an HTTP server that maintains the correct responses to user requests in memory. If two users request the same web page or API call, only one request will go to your backend; the other will be serviced out of memory in the cache  

web caching server can be used as sidecar pattern  

> **caching can break session tracking**  
Instead, you need to use something like a cookie or HTTP header for session tracking.
>The reason for this is that if you use default IP address affinity and load balancing, all requests will be sent from the IP addresses of the cache, not the end user of your service.   

![alt text](image-2.png)

#### Rate Limiting and Denial-of-Service Defense

varnish has a throttle module that can be configured to provide throttling based on IP address and request path, as well as whether or not a user is logged in.  

#### what is the difference between shard and replica

**Shard (Stateful Scaling & Isolation)**  

- A shard is a single replica or node that is only capable of serving a subset of all requests.

- It is generally used for building stateful services when the size of the data/state is too large to fit on a single machine. It enables you to scale a service horizontally based on data size.

- it can be used in stateless services to create an isolation boundary. If a "poison request" (a request that crashes the system) comes in, it will only take down that specific shard rather than the entire service __ if the poison requests come in a large enough volume, they can take down all of the replicas. In such systems, sharding can form an isolation boundary that protects the majority of the requests from the poison ones. Though the poison requests may take out the entire shard, that will only be a fraction of the requests that the system processes..

- The primary reason for sharding the data is because the size of the state is too large to be served by a single machine

**Replica (Reliability & Throughput)**  

- Replicas are entirely homogeneous nodes where each one is capable of serving every single incoming request.

- Each replica holds the exact same data or logic. Inbound traffic is typically distributed evenly among them.

- It is generally used for stateless services to provide reliability, redundancy, and scaling for request volume (Requests Per Second). If one replica fails, others can seamlessly take its place.

| Feature | Sharded Service | Replicated Service|
|---|---|----|
|Data Scope|Each node holds a unique subset of data.|Each node holds the exact same data.|
|Request Handling|Node can only handle requests mapped to its shard.|Any node can handle any request.|
|Primary Target|Stateful services (large datasets).|Stateless services (high traffic/redundancy).|
|Scale Driver|Scaled in response to the size of the state.|Scaled in response to traffic volume.|


**hit rate**  
is the percentage of the time that your cache contains the data for a user request. Ultimately, the hit rate determines the overall capacity of your distributed system and affects the overall capacity and performance of your system.  


**Example**  
Imagine, if you will, that you have a request-serving layer that can handle 1,000 RPS. After 1,000 RPS, the system starts to return HTTP 500 errors to users. If you place a cache with a 50% hit rate in front of this request-serving layer, adding this cache increases your maximum RPS from 1,000 RPS to 2,000 RPS. To understand why this is true, you can see that of the 2,000 inbound requests, 1,000 (50%) can be serviced by the cache, leaving 1,000 requests to be serviced by your serving layer. In this instance, the cache is fairly critical to your service, because if the cache fails, then the serving layer will be overloaded and half of all your user requests will fail. Given this, it likely makes sense to rate your service at a maximum of 1,500 RPS rather than the full 2,000 RPS. If you do this, then you can sustain a failure of half of your cache replicas and still keep your service stable.  

**hand on**

- Deploying an Ambassador and Memcache for a Sharded Cache

## very difficlt need to read agin after study kebernates

___

## Scatter/Gather

A tree-based architectural pattern consisting of a root node and multiple leaf nodes.

When a request comes in, the root "scatters" (farms out) the computation tasks to all the leaf nodes simultaneously. Each leaf node processes a portion of the work and returns a partial result. The root then "gathers" and merges these partial responses into a single, complete answer for the client.


Unlike previous patterns that scale for request volume (replication) or data size (sharding), scatter/gather scales for responsiveness and time. It uses **parallel processing** to drastically reduce request latency. 


![alt text](image-3.png)

- quite useful when you have a large amount of mostly independent processing that is needed to handle a particular request. With such problems, it is relatively easy to spread the computation required across multiple different independent processors.
- no longer bound by the number of cores we can get on a single machine, as well as ensure that the bottleneck in our process continues to be CPU, since the memory, network, and disk bandwidth are all spread across a number of different machines. 

**Example**  
onsider the task of searching across a large database of documents for all documents that contain the words “cat” and “dog.” One way to perform this search would be to open up all of the documents, read through the entire set, searching for the words in each document, and then return to the user the set of documents that contain both words.  

- To make request processing faster, you can build an index. __ this will be helpful incase of one word, what about if we need conjunctions of words
  - implement this algorithm on a single machine. Step one would be to use the index to look up the list of documents containing cat.
  - Step two would be to use the index to look up the list of documents containing dog.
  - And the final step would be to find the intersection, the documents which are present in both lists. Looking at these steps

___

#### Functions and Event-Driven Processing

FaaS(serverless computing) implementations have also emerged running on top of cluster orchestrators in private cloud or physical environments.

