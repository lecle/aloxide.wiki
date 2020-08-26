![Untitled Diagram (2)](https://user-images.githubusercontent.com/1095042/91282727-a8cf8500-e7c4-11ea-8b08-3ed5a3e3c206.png)

## Component

### Abstraction
Abstraction (`aloxide-abstraction`) is a module consisting of a set of APIs that abstracts blockchain softwares. In the above diagram each bridge module has the abstraction module as a dependency and the abstraction users and the api gateway use bridges through the abstraction module included in bridges.

- [#7](https://github.com/lecle/aloxide/issues/7) As a user I want to design an entity to be deployed as a smart contract table to specific blockchain so that I can design my dApp's domains
- [#18](https://github.com/lecle/aloxide/issues/18) As a user I want to create a smart contract table from an entity so that I can deploy the table to blockchain and do something with it
- [#19](https://github.com/lecle/aloxide/issues/19) As a user I want to read items from the table so that I can do something with them
- [#21](https://github.com/lecle/aloxide/issues/21) As a user I want to allow the application users to store something in the table so that every node in the blockchain network can protect it from being tempered

### Bridge
Bridge (`aloxide-bridge-can`, `aloxide-bridge-eos`, `aloxide-bridge-icon`) is a module that implements the abstraction for given blockchain software.

- [#20](https://github.com/lecle/aloxide/issues/20) As a user I want to write a bridge for my favorite distributed ledger with minimum effort so that I can run Aloxide based applications on the ledger without a big cost
- [#22](https://github.com/lecle/aloxide/issues/22) As a user I want to plug my dApp into EOSIO so that I can run it on EOS-based networks
- [#23](https://github.com/lecle/aloxide/issues/23) As a user I want to plug my dApp into ICON so that I can run it on ICON-based networks

### API Gateway
API gateway (`aloxide-api-gateway`) is a standalone application server providing useful features for dApp development like mirroring as well as GraphQL APIs to interact blockchains.

- [#24](https://github.com/lecle/aloxide/issues/24) As a user I want to run the api gateway standalone so that I can use and customize it for my dApp development
- [#25](https://github.com/lecle/aloxide/issues/25) As a user I want to configure a data store that the api gateway will use to manage data so that I can use my favorite one or existing one from other applications
- [#26](https://github.com/lecle/aloxide/issues/26) As a user I want to mirror a smart contract table into a corresponding table of the data store in the api gateway so that I can call sophisticated queries to the table in the api gateway

### SDK
SDK (`aloxide-sdk-xxx`) is basically a client of the API Gateway and the abstraction module with useful features for a given platform.

- [#27](https://github.com/lecle/aloxide/issues/27) As a user I want to use a well-made SDK so that I don't need to reinvent the wheel
