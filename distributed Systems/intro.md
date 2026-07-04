# intro

> **Bookmark / Summary**  
- [What is distributed systems](#what-is-distributed-systems)
- [Type of comunication](#type-of-comunication)
- [Why we need distributed systems](#why-we-need-distributed-systems)
- [Stateless distributed systems](#statless-distributed-systems)
- [Dealing with fault tolerance](#dealing-with-fault-tolerance)
- [Fault tolerance vs recovering](#fault-tolerance-vs-recovering)
- [Type of problems](#type-of-problems)
- [Distributed consensus](#distributed-consensus)

## what is distributed systems

it is a way for splitting computation and state or one of them in different machine (async) comunication 

### Type of comunication  

- IPC __ Intra process comunication
- RPC __ remote process comunication

### why we need distributed systems

1. avalibility __ to provide your services for different users, in different location with differenet policy
2. durability __ could be same as availability but in context of error where the service need to be exist in case of failure
3. scalability

### statless distributed systems

when you separated the state in different machine, this is the chapest way of creating the DS  
**statful DS**  
في الحالة دي بيكون غندي اكتر من جهاز كل واحد عنده state 

- duplicate the data in the available states __ strongly consistent (replica)  
- data should be sync but it take time to sync __ eventual consistent  (user may get different data based on the serving machine)
- state splitted over the existing machine __ partition or shard 
    if one of those machine has failure some of the data will be lost

**dealing with fault tolerance**  

- node failures 
  1. stop fail (hard fail) __ down or up
  2. green fail (byzantine failure) __ node is still up but miss-beheivour (the hardest part)
- network failure
  1. stop fail(hard sail) __ not connected to the network anymore
  2. greey fail
    Exampe partitioning part of the network is still connected and the other is dropped (CAP) refer to **P**  

### fault tolerance vs recovering

recovering means that the issue will happened and affect the system, then recovery mode will correct the state  
fault tolerance means design solution for like standby node   

### Type of problems

  1. **two generals problems**  الفكرة ان كل حاجه ببعتها بنتظر ليها رد بالتاكيد وهنا لازم يتحدد نهاية للقصة  
  **consensus, common knowledge**  
    means to reach the common state need infinite aknowledge to confirm the communicaiton.  
  2. **Byzantine**  
    receive the message but in incorrect state of the system, delay  

### Distributed consensus

 1. paxos
 2. raft
 3.distributed logs __ logdevice

___

# understand the operation

calls in system always contains tow time  

 1. invocation time
 2. completion time
if there is overlap between the invoication of two separate operation, concurrent execuation  
if it's totally separated and one executed at time, sequential execuation __ single core singel thread  

**node**  
represent single core single thread  

****anatomy****  
> you have a hashmap (key-value store) with set of operations (set,get). and many operations are executed in  the same hashmap, which depend on RPC, where you have time between the invocation time and the completion time. this execuation is concurrently running
>
> contains overlap  
> if c1 set k1, v1 and in the same time c2 get k1, we need to semuilate the sequential execuation by let c2 wait until c1 operation finalized  
> this simulate the strongly consistant system

**solution one**  
while we have different machines and each machine need to update the hashmap state __ the hashmap state is stored in separated mahine  
_in this case we designed a single point of failure application_

**solution two**  
add replica of the hashmap in each node  

1. c1 -> set (k1, v1)
2. c2 -> set (k1, v2)
3. n1 -> publish k1, v1

_this solution may end up with unconsistance state_  
_**we need to add order for execuation to define the state log**_  
this will help to order the execuation and avoid override and unconsistance

> command + state -> new state 

**strong consistancy**
  exists in the sequential model by default, one execuation at time __ means the most trusted state for the communication  

**single point of failure**  
 to depend in single point  

**state machine replication(SMR)**  
there is important thing in execation is the order initially you may think of timestamp but it's not that guarnted for this action  

**optimal solution**  
used instraction sequence order  

image you have many nodes and each one need to be synced with the rest the best way to do this is to  

- start from the same initial state
- have the same algorithm
- use the same order of execuation (c1,c2, ..etc) command
**OR**  
- from an existing snapshot
- take the next command

علشان نتفق على الترتيب دا عندنا حلين الاول يبقى عندنا leader node التاني كل مرة واحده منهم تقوم بالدور دا  

> use sequence number, which agreed between all the nodes, who responsibile for adding the sequence number to avoid ending up with unconsistance  state  

_if we have the ability to store the sequence number for the operation and store all the execuation operation_ __this end up with log  

**distributed log**  
> like a consistance view for some records can help us do replication. 

> **database replication** is a type of this distributed system, where is start from empty state and store the list of execuation in sequence order you can replicate it in any time  

**terms for search**  

- leader election
- failover __ switch between leader in case of failure

_**example (distributed consensus protical)**_

  as we agreed that the sequence of execuation will be the source of truth and will help in replicaiton  

this bring up new issue, how to save sequence logs and ensure it doesn't have the issue of single point of failure  

- if we depend on single node to save the sequence log and sync the execuation (single point of failure)
- instead of that we need to define leader for each write by using algorithm for leader election
- this idea was represented in **Paxos** __ where each node can write, where the leader election is select for each write
  - paxos was implement with many solutions
  - is used by many large systems like
    1. chubby distributed locking (google)
    2. spanner __ google db
    3. zookeeper
    4. apache cassandra
- simple implementation for this idea is **raft**