Welcome to the SQLDBA wiki!

SQL Architecture 
3 components:
1. _**SQL Server Network Interface (SNI) Layer**_
1. _**Relational Engine**_
1. _**Storage Engine**_

￼

# 1.SQL Server Network Interface (SNI) Layer:
Network Interface layer that makes it possible for SQL Server to communicate with external environments. 
These are the main protocols currently associated with SQL Server:
* Shared memory
* Named pipes
* TCP/IP
* TDS (Tabular Data Stream)
1.1 Shared Memory
Shared memory is the simplest protocol, used by default for local connections, when the client application and the SQL Server are located on the same machine.
1.2 Named Pipes
Named pipes is a protocol that can be used in case the client application and the SQL Server are connected via a local area network (LAN). By default, this protocol is disabled; you can enable it using the SQL Configuration Manager. The default port for named pipes in SQL Server is 445.
1.3 TCP/IP
The most important of the bunch, TCP/IP is the primary protocol that connects to SQL Server remotely, using an IP address and a port number. This is required when the client application and the SQL Server are installed on separate machines. The default TCP port utilized by SQL Server is 1433; however, it is recommended to change the port after installing SQL Server.
1.4 TDS (Tabular Data Stream)
Tabular Data Stream is an application-level protocol that is applied to transfer requests and responses between client applications and SQL Server systems. The client typically establishes a long-standing connection with the server. As soon as the connection is established, TDS messages become the means of communication between the client application and the database server. It is also possible for a server to act as a client, which requires a separate TDS connection.

# 2. Database Engine
Database engine is the primary component of the SQL Server architecture; it is used to store and process data, comprising 2 components: the relational engine and the storage engine. The relational engine is responsible for query processing, while the storage engine deals with storage and retrieval of data from storage systems. 

2.1 Relational Engine
The relational database engine in SQL Server is also known as the query processor. it requests data from the storage engine and processes the results to be returned to the user.
The relational engine includes 3 main components: Query Parser, Optimizer, and Query Executor.
2.1.1 CMD Parser (Query Parser)
The CMD Parser (also known as the Query Parser) is the component that receives the query, checks it for syntactic(examines the user’s input query and checks whether it is correct syntax-wise) and semantic(analyzes whether the queried table and column exist in the database schema) errors, and eventually generates a query tree.
2.1.2 Optimiser
The Optimiser proceeds to create the cheapest execution plan for the query; that is, to minimize its run-time as much as possible. The calculation of their cost is based on CPU and memory usage, as well as input/output needs.
2.1.3 Query Executor
Finally, the Query Executor calls the access method. Once the required data is retrieved from the storage engine, it proceeds to the Server Network Interface in the protocol layer and is sent to the user. 

# 3. Storage Engine
The storage engine handles the storage and retrieval of actual data when requested by the user. The work of the Storage Engine is to store data in a storage system like Disk or SAN and retrieve the data when needed. 
3.1 Access Method
It acts as an interface between query executor and Buffer Manager/Transaction Logs.
Access Method itself does not do any execution.
The first action is to determine whether the query is:
1. Select Statement (DDL)
2. Non- Select Statement (DDL & DML)
Depending upon the result, the Access Method takes the following steps:
1. If the query is DDL, SELECT statement, the query is pass to the Buffer Manager for further processing.
2. And if query if DDL, NON-SELECT statement, the query is pass to Transaction Manager. This mostly includes the UPDATE statement.
3.1.1 Buffer Manager
Buffer manager manages core functions for modules below:
* Plan Cache: The buffer manager looks for the existing execution plan stored in the Plan Cache.
* Data Parsing: The buffer manager then provides access to the needed data.
* Dirty Page
Dirty Page
It is stored as a processing logic of Transaction Manager. We will learn in detail in Transaction Manager section.
3.1.2 Transaction Manager
Transaction Manager is invoked when access method determines that Query is a Non-Select statement.
3.1.2.1 Log Manager
* Log Manager keeps a track of all updates done in the system via logs in Transaction Logs.
* Logs have Logs Sequence Number with the Transaction ID and Data Modification Record.
* This is used for keeping track of Transaction Committed and Transaction Rollback.
3.1.2.2 Lock Manager
* During Transaction, the associated data in Data Storage is in the Lock state. This process is handled by Lock Manager.
* This process ensures data consistency and isolation. Also known as ACID properties.
Execution Process
* Log Manager start logging and Lock Manager locks the associated data.
* Data’s copy is maintained in the Buffer cache.
* Copy of data supposed to be updated is maintained in Log buffer and all the events updates data in Data buffer.
* Pages which store the data is also known as Dirty Pages.
* Checkpoint and Write-Ahead Logging: This process run and mark all the page from Dirty Pages to Disk, but the page remains in the cache. Frequency is approximately 1 run per minute.But the page is first pushed to Data page of the log file from Buffer log. This is known as Write Ahead Logging.
* Lazy Writer: The Dirty page can remain in memory. When SQL server observes a huge load and Buffer memory is needed for a new transaction, it frees up Dirty Pages from the cache. It operates on LRU – Least recently used Algorithm for cleaning page from buffer pool to disk.


# Summary:
* Three Type of Client Server Architecture exist: 1) Shared Memory 2) TCP/IP 3)Named Pipes
* TDS, developed by Sybase and now owned by Microsoft, is a packet which is encapsulated in Network packets for data transfer from the client machine to the server machine.
* Relational Engine contains three major components:CMD Parser: This is responsible for Syntactic and Semantic error & finally generate a Query Tree. Optimizer: Optimizer role is to find the cheapest, not the best, cost-effective execution plan. Query Executor: Query executer calls Access Method and provides execution plan for data fetching logic required for execution.
* Three type of files exists Primary file, Secondary file, and Log files.
* Storage Engine: Has following important componentsAccess Method: This Component Determine whether the query is Select or Non-Select Statement. Invokes Buffer and Transfer Manager accordingly. Buffer Manager: Buffer manager manages core functions for Plan Cache, Data Parsing & Dirty Page. Transaction Manager: It manager Non-Select Transaction with help of Log and Lock Managers. Also, facilitates important implementation of Write Ahead logging and Lazy writers.


