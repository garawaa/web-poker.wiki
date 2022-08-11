### Protocol
The WebPoker system is based on EPPR/SN protocol, we design the protocol and implement the solution in this repository.

You can get a copy here: https://docs.google.com/document/d/1gBXpZ4h8RLj_pJVv9hG6ApM5y0AJc0k10xR1c9yYKWg/edit

In these document you can get a description about the structure of the system.

### Summary
In simple words, the backend is divided in two layers, the central servers and the external servers, the central servers are ApiServer and Orchestrator. The ApiServer is a Rest Interface to get information from persistence. The Orchestrator is the manager in charge to registration of any room server in the network and put these statuses in the persistence engine (in this implementation is MySQL or MariaDB). By other hand, you have External servers, this layer is name for all rooms as a group. All of parts are are in a individual project (Room, Api and Orchestrator) additionally you have a Exchange wich is a shared module of classes.