# How to implement rollback database when the fork-chain appears on EOS?

**1. Which fork-chain?**

A chain fork consists of splitting a pre-existing blockchain and creating a separate chain. The separate chain shares the same historical data as the original chain up until the moment of the chain fork.


**_For example:_**

We have 25 Block Producers (BP) and each BP connecting to an API node.
We suppose at a time in the future, an API node is disconnected to BP but the user continues to push the transactions, at this point fork-chain will appear.
After that this API node re-connect to the BP, the fork-chain will be deleted.

![Screen Shot 2020-11-17 at 16 35 19](https://user-images.githubusercontent.com/38729663/99372671-1803d380-28f3-11eb-81d3-b0820a23a0d0.png)

**2. What's the issue if fork-chain occurs?**

We suppose that the demux's logic of DAPP pulls Head block not irreversible block from EOS, so that when fork-chain occurs demux still pull data from fork-chain and update these data to the database, and then nothing happened if fork-chain wasn't detected. But unluckily, it will be detected follow it's a big problem that we have so many records was wrong already updated.

**3. The idea to resolved data updated on fork-chain**

Create a new table in the database to store the old data of other entities, should call it is History or other names (it’s up to you)
When each entity was updated, old data of this entity also update to the History table
At the time, fork-chain detected we will get data from the History table and revert them.

**4. Implementation**

Please check it at https://github.com/lecle/aloxide/pull/121

***

_References_

[Everything you wanted to know about EOS forks but were afraid to ask](https://medium.com/@WORBLI/everything-you-wanted-to-know-about-forks-but-were-afraid-to-ask-932259652b71)

[Understanding the EOSIO code fork chain](https://medium.com/eosys/understanding-the-eosio-code-fork-chain-19114758d09d)