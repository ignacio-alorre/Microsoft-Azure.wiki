### Q1

A company builds an application to allow developers to share and compare code. The conversations, code snippets, and links shared by people in the application are stored in a Microsoft Azure SQL Database instance.

The application allows searches of historical conversations and code snippets.

When users share code snippets, the code snippet is compared against previously share code snippets by using a combination of Transact-SQL functions including ```SUBSTRING```, ```FIRST_VALUE```, and ```SQRT```. If a match is found, a link to the match is added to the conversation.

Customers report the following issues:

* **Delays** occur during **live conversations**
* A **delay** occurs **before matching links** appear after code snippets are added to conversations

You need to resolve the performance issues. Which technologies should you use?

To answer, select the appropriate technologies to the correct issues. Each technology may be used once, more than once, or not at all. You may need to select the content.

**Delay in Conversations** :

* Columnstore index
* non-durable table
* meterialized view
* memory-optimized tabe ??

**Delay in match links** :

* Columnstore index
* non-durable table
* meterialized view ??
* memory-optimized tabe

### Q2

You are implementing automatic tuning mode for Azure SQL databases.
Automatic tuning is configured as shown in the following table.
```
Option 		|	 Server Level 		|	 Database Level
force plan 		Inherited 			 Inherited
create index 		Inherited 			 Inherited
drop index 		Inherited 			 Inherited
```

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

Drop index for database is on:

* Yes ??
* No

Create index for database is on:

* Yes ??
* No

Force plan for database is on:

* Yes ??
* No

### Q3

Your company uses Microsoft Azure SQL Database configured with Elastic pools. You use Elastic Database jobs to run queries across all databases in the pool.

You need to analyze, troubleshoot, and report on components responsible for running Elastic Database jobs.

You need to determine the component responsible for running job service tasks.

Which components should you use for Elastic pool job services task of Job metadata and state? 

**Job metadata and state**:

* Control Database
* Azure Service Bus
* Azure Storage
* Job Service ??

**Execution results and diagnostics**:

* Control Database ??
* Azure Service Bus
* Azure Storage
* Job Service


### Q4

Your company uses Azure SQL Database and Azure Blob storage.

All data at rest must be encrypted by using the company’s own key. 

The solution must minimize administrative effort and the impact to applications which use the database.

You need to configure security.

What should you implement for Azure Storage ?

To answer, select the appropriate option in the answer area.

* Azure data encryption ??
* secure transport layer security (TLS)
* storage account keys
* default storage service encryption

### Q5

You manage a Microsoft Azure SQL Data Warehouse Gen2.

Users report slow performance when they run commonly used queries. Users do not report performance changes for infrequently used queries.

You need to monitor resource utilization to determine the source of the performance issues.

Which metric should you monitor?

* Cache used percentage  ??
* Local tempdb percentage
* DWU percentage
* CPU percentage
* Data IO percentage

### Q6

You develop a data ingestion process that will import data to a Microsoft Azure SQL Data Warehouse. The data to be ingested resides in parquet files stored in an Azure Data Lake Gen 2 storage account.

You need to load the data from the Azure Data Lake Gen 2 storage account into the Azure SQL Data Warehouse.

Solution:

1. Create a remote service binding pointing to the Azure Data Lake Gen 2 storage account
2. Create an external file format and external table using the external data source
3. Load the data using the CREATE TABLE AS SELECT statement

Does the solution meet the goal?

* Yes ??
* No

Solution:

1. Create an external data source pointing to the Azure Data Lake Gen 2 storage account
2. Create an external file format and external table using the external data source
3. Load the data using the CREATE TABLE AS SELECT statement

Does the solution meet the goal?

* Yes ??
* No

### Q7

You have an Azure SQL database named DB1 that contains a table named ```Table1```. ```Table1``` has a field named ```Customer_ID``` that is ```varchar(22)```.

You need to implement masking for the ```Customer_ID``` field to meet the following requirements:

  * The first two prefix characters must be exposed.
  * The last four prefix characters must be exposed.
  * All other characters must be masked.

Solution: You implement data masking and use a credit card function mask.

Does this meet the goal?

* Yes
* No ??


### Q8

A company manages several on-premises Microsoft SQL Server databases.

You need to migrate the databases to Microsoft Azure by using a backup process of Microsoft SQL Server.

Which data technology should you use?

* Azure SQL Database single database
* Azure SQL Data Warehouse
* Azure Cosmos DB
* Azure SQL Database Managed Instance ??

### Q9

You need to receive an alert when Azure SQL Data Warehouse consumes the maximum allotted resources.

Which resource type and signal should you use to create the alert in Azure Monitor? To answer, select the appropriate options in the answer area. 

**Signal**:

* CPU used
* Data IO percentage
* DWU limit ??
* DWU used

**Resource Type:**

* Resource group
* SQL server
* SQL data warehouse ??
* Subscription

### Q10

Your company uses Microsoft Azure SQL Database configured with Elastic pools. You use Elastic Database jobs to run queries across all databases in the pool.

You need to analyze, troubleshoot, and report on components responsible for running Elastic Database jobs.

You need to determine the component responsible for running job service tasks.

Which components should you use for each Elastic pool job services task?

Execution results and diagnostics:

* Control Database
* Azure Service Bus
* Azure Storage
* Job Service ??

### Q11

Your company uses Azure SQL Database and Azure Blob storage.

All data at rest must be encrypted by using the company’s own key. 

The solution must minimize administrative effort and the impact to applications which use the database.

You need to configure security.

What should you implement for Azure SQL Database?

To answer, select the appropriate option in the answer area.

* always encrypted ??
* cell-level encryption
* row-level security
* transparent data encryption

### Q12

You are developing the data platform for a global retail company. The company operates during normal working hours in each region. The analytical database is used once a week for building sales projections.

Each region maintains its own private virtual network.

Building the sales projections is very resource intensive are generates upwards of 20 terabytes (TB) of data.

Microsoft Azure SQL Databases must be provisioned.

* Database provisioning must maximize performance and minimize cost
* The daily sales for each region must be stored in an Azure SQL Database instance
* Once a day, the data for all regions must be loaded in an analytical Azure SQL Database instance

You need to provision Azure SQL database instances.

How should you provision the database instances? 

To answer, Select the appropriate Azure SQL products to the correct databases. Each Azure SQL product may be used once, more than once, or not at all. You may need to select the content.

Weekly Analysis :

* Azure SQL Database elastic pools
* Azure SQL Database premium
* Azure SQL Database Managed Instance
* Azure SQL Database Hyperscale ??

### Q13

A company builds an application to allow developers to share and compare code. The conversations, code snippets, and links shared by people in the application are stored in a Microsoft Azure SQL Database instance.

The application allows for searches of historical conversations and code snippets.

When users share code snippets, the code snippet is compared against previously share code snippets by using a combination of Transact-SQL functions including SUBSTRING, FIRST_VALUE, and SQRT. If a match is found, a link to the match is added to the conversation.

Customers report the following issues:

* Delays occur during live conversations
* A delay occurs before matching links appear after code snippets are added to conversations

You need to resolve the performance issues.

Which technologies should you use?

To answer, select the appropriate technologies to the correct issues. Each technology may be used once, more than once, or not at all. You may need to select the content.

Delay in Conversations:

* Columnstore index
* non-durable table
* meterialized view
* memory-optimized tabe


Delay in match links :

* Columnstore index
* non-durable table
* meterialized view
* memory-optimized tabe

### Q14

You are implementing automatic tuning mode for Azure SQL databases.

Automatic tuning is configured as shown in the following table.


Option 		|	 Server Level 		|   Database Level
-------------------------------------------------------
force plan 		Inherited 			Inherited
create index 		Inherited 			Inherited
drop index 		Inherited 			Inherited



For each of the following statements, select Yes if the statement is true. Otherwise, select No.

drop index for database is on :

* Yes
* No

### Q15

You need to receive an alert when Azure SQL Data Warehouse consumes the maximum allotted resources.

Which resource type and signal should you use to create the alert in Azure Monitor? To answer, select the appropriate options in the answer area.

Resource type :

* Resource group
* SQL server
* SQL data warehouse
* Subsciption

### Q16

You are developing the data platform for a global retail company. The company operates during normal working hours in each region. The analytical database is used once a week for building sales projections.

Each region maintains its own private virtual network.

Building the sales projections is very resource intensive are generates upwards of 20 terabytes (TB) of data.

Microsoft Azure SQL Databases must be provisioned.

* Database provisioning must maximize performance and minimize cost
* The daily sales for each region must be stored in an Azure SQL Database instance
* Once a day, the data for all regions must be loaded in an analytical Azure SQL Database instance

You need to provision Azure SQL database instances.

How should you provision the database instances fopr daily sales? 

Daily Sales :

* Azure SQL Database elastic pools
* Azure SQL Database premium
* Azure SQL Database Managed Instance
* Azure SQL Database Hyperscale

### Q17

You manage a Microsoft Azure SQL Data Warehouse Gen 2.

Users report slow performance when they run commonly used queries. Users do not report performance changes for infrequently used queries.

You need to monitor resource utilization to determine the source of the performance issues.

Which metric should you monitor?

* Cache used percentage
* Local tempdb percentage
* DWU percentage
* CPU percentage
* Data IO percentage

### Q18

You have an Azure SQL database that has masked columns.

You need to identify when a user attempts to infer data from the masked columns.

What should you use?

* Azure Advanced Threat Protection (ATP)
* custom masking rules
* Transparent Data Encryption (TDE)
* auditing

### Q19

Contoso, Ltd. plans to configure existing applications to use Azure SQL Database.

When security-related operations occur, the security team must be informed.

You need to configure Azure Monitor while minimizing administrative effort.

Which three actions should you perform? Each correct answer presents part of the solution.

### Q20

You have an Azure SQL database named DB1 that contains a table named Table1. Table1 has a field named Customer_ID that is varchar(22).

You need to implement masking for the Customer_ID field to meet the following requirements:

* The first two prefix characters must be exposed.
* The last four prefix characters must be exposed.
* All other characters must be masked.

Solution: You implement data masking and use a credit card function mask.

Does this meet the goal?

* Yes
* No

A. Create a new action group to email alerts@contoso.com.<br>
B. Use alerts@contoso.com as an alert email address.<br>
C. Use all security operations as a condition.<br>
D. Use all Azure SQL Database servers as a resource.<br>
E. Query audit log entries as a condition.<br>

* ACD
* ABC
* BCD
* CDE

### Q21

A company has a SaaS solution that uses Azure SQL Database with elastic pools. The solution will have a dedicated database for each customer organization. Customer organizations have peak usage at different periods during the year.

Which two factors affect your costs when sizing the Azure SQL Database elastic pools? Each correct answer presents a complete solution.

A. maximum data size<br>
B. number of databases<br>
C. eDTUs consumption<br>
D. number of read operations<br>
E. number of transactions<br>

* AC
* AB
* BC
* CD

### Q22

A company plans to use Azure SQL Database to support a mission-critical application.

The application must be highly available without performance degradation during maintenance windows.

You need to implement the solution.

Which three technologies should you implement? Each correct answer presents part of the solution.


A. Premium service tier<br>
B. Virtual machine Scale Sets<br>
C. Basic service tier<br>
D. SQL Data Sync<br>
E. Always On availability groups<br>
F. Zone-redundant configuration<br>

* AEF
* ABC
* CDF
* FAB

### Q23

A company manages several on-premises Microsoft SQL Server databases.

You need to migrate the databases to Microsoft Azure by using a backup process of Microsoft SQL Server.

Which data technology should you use?

* Azure SQL Database single database
* Azure SQL Data Warehouse
* Azure Cosmos DB
* Azure SQL Database Managed Instance

### Q24

A company has a SaaS solution that uses Azure SQL Database with elastic pools. The solution contains a dedicated database for each customer organization. Customer organizations have peak usage at different periods during the year.

You need to implement the Azure SQL Database elastic pool to minimize cost.

Which option or options should you configure?


* Number of transactions only
* eDTUs per database only
* Number of databases only
* CPU usage only
* eDTUs and max data size

### Q25

You are a data architect. The data engineering team needs to configure a synchronization of data between an on-premises Microsoft SQL Server database to Azure SQL Database.

Ad-hoc and reporting queries are being overutilized the on-premises production instance. The synchronization process must:

* Perform an initial data synchronization to Azure SQL Database with minimal downtime
* Perform bi-directional data synchronization after initial synchronization

You need to implement this synchronization solution.

Which synchronization method should you use?

* transactional replication
* Data Migration Assistant (DMA)
* backup and restore
* SQL Server Agent job
* Azure SQL Data Sync


