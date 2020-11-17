# How to implement a rollback database when the fork chain appears on EOS?

**1. Which fork-chain?**

A chain fork consists of splitting a pre-existing blockchain and creating a separate chain. The separate chain shares the same historical data as the original chain up until the moment of the chain fork.


**_For example:_**

We have 25 Block Producers (BP) and each BP connecting to an API node.
We suppose at a time an API node is disconnected to BP but the user continues to push the transaction, at this point fork-chain will appear.
After that this API node re-connect to the BP, the fork-chain will be deleted.

![Screen Shot 2020-11-17 at 16 35 19](https://user-images.githubusercontent.com/38729663/99372671-1803d380-28f3-11eb-81d3-b0820a23a0d0.png)

**2. The idea to resolved data updated on fork-chain**

Create a new table in the database to store the old data of other entities, should call it is History or other names (it’s up to you)
When each entity was updated, old data of this entity also update to the History table
At the time, fork-chain detected we will get data from the History table and revert them.

**3. Implementation**

Please check it at https://github.com/lecle/aloxide/pull/121

