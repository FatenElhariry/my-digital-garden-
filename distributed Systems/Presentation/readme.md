# distributed systems and consensus pattern

## understanding and anatomy

### what is the issue

the simplest form is that we have a char in cenima and want to book it, making sure that all cluster node has the same state and provide the same data **consistance** how to ensure that all nodes in the given cluster have the same state and can do the same task without conflict or error

> out of the given context try to imagen we handle this task over hasmap for example where we have set of clients and each client can do two operation  
> 1. write -> set(k1, v1)
> 2. read -> get (k1)

in this case each node has the right to write and read whenever received a request

now we come up with new question

#### is it should be the case?!! how we can ensure the consistance between the nodes

also as we are discussing now the distributed systems design we need to ensure CAP theorem

we can start with avaliablity, where at any point of failure we can failover with the node which identical to the current running one **database cluster**

##### what happened in database failover cases

**how the data synced between different node**  
