### Q1

A company builds an application to allow developers to share and compare code. The conversations, code snippets, and links shared by people in the application are stored in a Microsoft Azure SQL Database instance. The application allows for searches of historical conversations and code snippets.

When users share code snippets, the code snippet is compared against previously share code snippets by using a combination of Transact-SQL functions including ```SUBSTRING```, ```FIRST_VALUE```, and ```SQRT```. If a match is found, a link to the match is added to the conversation.

Customers report the following issues:

* Delays occur during live conversations
* A delay occurs before matching links appear after code snippets are added to conversations

You need to resolve the performance issues.

Which technologies should you use?

To answer, select the appropriate technologies to the correct issues. Each technology may be used once, more than once, or not at all. You may need to select the content.

Delay in Conversations :

* Columnstore index
* non-durable table
* meterialized view
* memory-optimized tabe


### Q4

You need to receive an alert when Azure SQL Data Warehouse consumes the maximum allotted resources.

Which resource type and signal should you use to create the alert in Azure Monitor? To answer, select the appropriate options in the answer area.

Signal :

* CPU used
* Data IO percentage
* DWU limit
* DWU used


### Q5

You need to receive an alert when Azure SQL Data Warehouse consumes the maximum allotted resources.

Which resource type and signal should you use to create the alert in Azure Monitor? To answer, select the appropriate options in the answer area.

Resource type :

* Resource group
* SQL server
* SQL data warehouse
* Subsciption

### Q6

You are implementing automatic tuning mode for Azure SQL databases.

Automatic tuning is configured as shown in the following table.

```
Option 			|	Server Level	|	Database Level
.....................................................................................
force plan 		Inherited 			Inherited
create index 		Inherited 			Inherited
drop index 		Inherited 			Inherited
```

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

Drop index for database is on :

* Yes
* No

Force plan for database is on :

* Yes
* No

### Q8

You have a new Azure Data Factory environment.

You need to periodically analyze pipeline executions from the last 60 days to identify trends in execution duration. The solution must use Azure Log Analytics to query the data and create charts.

for Log type which diagnostic settings should you configure in Data Factory? 

* ActivityRuns
* AllMetrics
* PipelineRuns
* TriggerRuns


### Q9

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


### Q10

You are a data engineer. You are designing a Hadoop Distributed File System (HDFS) architecture. You plan to use Microsoft Azure Data Lake as a data storage repository.

You must provision the repository with a resilient data schema. 

You need to ensure the resiliency of the Azure Data Lake Storage. 

What should you use Perform block creation, deletion and replication? 

* DataNode
* NameNode


What should you use Run operations on files and directories of the file system? 

* DataNode
* NameNode

What should you use for Provide data access to clients? 

* DataNode
* NameNode

### Q13

You manage a Microsoft Azure SQL Data Warehouse Gen 2.

Users report slow performance when they run commonly used queries. Users do not report performance changes for infrequently used queries.

You need to monitor resource utilization to determine the source of the performance issues.

Which metric should you monitor?

* Cache used percentage
* Local tempdb percentage
* DWU percentage
* CPU percentage
* Data IO percentage


### Q14

You manage a process that performs analysis of daily web traffic logs on an HDInsight cluster. Each of the 250 web servers generates approximately 10 megabytes (MB) of log data each day. All log data is stored in a single folder in Microsoft Azure Data Lake Storage Gen 2.

You need to improve the performance of the process.

Which two changes should you make? Each correct answer presents a complete solution.

A. Combine the daily log files for all servers into one file<br>
B. Increase the value of the mapreduce.map.memory parameter<br>
C. Move the log files into folders so that each day’s logs are in their own folder<br>
D. Increase the number of worker nodes<br>
E. Increase the value of the hive.tez.container.size parameter<br>

* AC
* AB
* BC
* CD

### Q15

A company has a real-time data analysis solution that is hosted on Microsoft Azure. The solution uses Azure Event Hub to ingest data and an Azure Stream Analytics cloud job to analyze the data. The cloud job is configured to use 120 Streaming Units (SU).

You need to optimize performance for the Azure Stream Analytics job.

Which two actions should you perform? Each correct answer present part of the solution.

A. Implement event ordering<br>
B. Scale the SU count for the job up<br>
C. Implement Azure Stream Analytics user-defined functions (UDF)<br>
D. Scale the SU count for the job down<br>
E. Implement query parallelization by partitioning the data output<br>
F. Implement query parallelization by partitioning the data input<br>

* BF
* AB
* BC
* CD

### Q16

Which two metrics should you use to identify the appropriate RU/s for the telemetry data? Each correct answer presents part of the solution.

A. Number of requests<br>
B. Number of requests exceeded capacity<br>
C. End to end observed read latency at the 99th percentile<br>
D. Session consistency<br>
E. Data + Index storage consumed<br>
F. Avg Troughput/s<br>

AE
AB
BC
CD

### Q18

You are monitoring the Data Factory pipeline that runs from Cosmos DB to SQL Database for Race Central.

You discover that the job takes 45 minutes to run.

What should you do to improve the performance of the job?


* Decrease parallelism for the copy activities.
* Increase that data integration units.
* Configure the copy activities to use staged copy.
* Configure the copy activities to perform compression.


### Q19

You need setup monitoring for tiers 6 through 8.

What should you configure?

* extended events for average storage percentage that emails data engineers
* an alert rule to monitor CPU percentage in databases that emails data engineers
* an alert rule to monitor CPU percentage in elastic pools that emails data engineers
* an alert rule to monitor storage percentage in databases that emails data engineers
* an alert rule to monitor storage percentage in elastic pools that emails data engineers


### Q20

You need to implement diagnostic logging for Data Warehouse monitoring.

Which log should you use?

* RequestSteps
* DmsWorkers
* SqlRequests
* ExecRequests


### Q21

You have an Azure SQL database that has masked columns.

You need to identify when a user attempts to infer data from the masked columns.

What should you use?

* Azure Advanced Threat Protection (ATP)
* custom masking rules
* Transparent Data Encryption (TDE)
* auditing


### Q22

Contoso, Ltd. plans to configure existing applications to use Azure SQL Database.

When security-related operations occur, the security team must be informed.

You need to configure Azure Monitor while minimizing administrative effort.

Which three actions should you perform? Each correct answer presents part of the solution.


A. Create a new action group to email alerts@contoso.com.<br>
B. Use alerts@contoso.com as an alert email address.<br>
C. Use all security operations as a condition.<br>
D. Use all Azure SQL Database servers as a resource.<br>
E. Query audit log entries as a condition.<br>

ACD
ABC
BCD
CDE

### Q23

Your company uses several Azure HDInsight clusters.

The data engineering team reports several errors with some applications using these clusters.

You need to recommend a solution to review the health of the clusters.

What should you include in your recommendation?


* Azure Automation
* Log Analytics
* Application Insights


### Q25

You plan to implement an Azure Cosmos DB database that will write 100,000 JSON every 24 hours. The database will be replicated to three regions. Only one region will be writable.

You need to select a consistency level for the database to meet the following requirements:

* Guarantee monotonic reads and writes within a session.
* Provide the fastest throughput.
* Provide the lowest latency.

Which consistency level should you select?

* Strong
* Bounded Staleness
* Eventual
* Session
* Consistent Prefix


### Q26

You have an Azure SQL database named DB1 that contains a table named Table1. Table1 has a field named Customer_ID that is varchar(22).

You need to implement masking for the Customer_ID field to meet the following requirements:

* The first two prefix characters must be exposed.
* The last four prefix characters must be exposed.
* All other characters must be masked.

Solution: You implement data masking and use a random number function mask.

Does this meet the goal?

* Yes
* No


### Q27

You have an Azure SQL database named DB1 that contains a table named Table1. Table1 has a field named Customer_ID that is varchar(22).

You need to implement masking for the Customer_ID field to meet the following requirements:

* The first two prefix characters must be exposed.
* The last four prefix characters must be exposed.
* All other characters must be masked.

Solution: You implement data masking and use a credit card function mask.

Does this meet the goal?

* Yes
* No

### Q28 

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

### Q29

You are developing a data engineering solution for a company. The solution will store a large set of key-value pair data by using Microsoft Azure Cosmos DB.

The solution has the following requirements:

* Data must be partitioned into multiple containers.
* Data containers must be configured separately.
* Data must be accessible from applications hosted around the world.
* The solution must minimize latency.

You need to provision Azure Cosmos DB.

* Cosmos account-level throughput.
* Provision an Azure Cosmos DB account with the Azure Table API. Enable geo-redundancy.
* Configure table-level throughput.
* Replicate the data globally by manually adding regions to the Azure Cosmos DB account.
* Provision an Azure Cosmos DB account with the Azure Table API. Enable multi-region writes.


### Q30

A company plans to use Azure Storage for file storage purposes. Compliance rules require:

* A single storage account to store all operations including reads, writes and deletes
* Retention of an on-premises copy of historical operations

You need to configure the storage account.

Which two actions should you perform? Each correct answer presents part of the solution.


A. Configure the storage account to log read, write and delete operations for service type Blob<br>
B. Use the AzCopy tool to download log data from $logs/blob<br>
C. Configure the storage account to log read, write and delete operations for service-type table<br>
D. Use the storage client to download log data from $logs/table<br>
E. Configure the storage account to log read, write and delete operations for service type queue<br>

AB
BC
CD
DE


### Q31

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


### Q32

A company is designing a hybrid solution to synchronize data and on-premises Microsoft SQL Server database to Azure SQL Database.

You must perform an assessment of databases to determine whether data will move without compatibility issues. You need to perform the assessment.

Which tool should you use?


* SQL Server Migration Assistant (SSMA)
* Microsoft Assessment and Planning Toolkit
* SQL Vulnerability Assessment (VA)
* Azure SQL Data Sync
* Data Migration Assistant (DMA)

### Q33


You are the data engineer for your company. An application uses a NoSQL database to store data. 

The database uses the key-value and wide-column NoSQL database type.

Developers need to access data in the database using an API.

You need to determine which API to use for the database model and type.

Which two APIs should you use?


A. Table API<br>
B. MongoDB API<br>
C. Gremlin API<br>
D. SQL API<br>
E. Cassandra API<br>

* BE
* AB
* BC
* CD


### Q34

The data engineering team manages Azure HDInsight clusters. The team spends a large amount of time creating and destroying clusters daily because most of the data pipeline process runs in minutes.

You need to implement a solution that deploys multiple HDInsight clusters with minimal effort.

What should you implement?

* Azure Databricks
* Azure Traffic Manager
* Azure Resource Manager templates
* Ambari web user interface


### Q35

A company manages several on-premises Microsoft SQL Server databases.

You need to migrate the databases to Microsoft Azure by using a backup process of Microsoft SQL Server.

Which data technology should you use?

* Azure SQL Database single database
* Azure SQL Data Warehouse
* Azure Cosmos DB
* Azure SQL Database Managed Instance


### Q36

A company has a SaaS solution that uses Azure SQL Database with elastic pools. The solution contains a dedicated database for each customer organization. Customer organizations have peak usage at different periods during the year.

You need to implement the Azure SQL Database elastic pool to minimize cost.

Which option or options should you configure?


* Number of transactions only
* eDTUs per database only
* Number of databases only
* CPU usage only
* eDTUs and max data size


### Q37

An application will use Microsoft Azure Cosmos DB as its data solution. The application will use the Cassandra API to support a column-based database type that uses containers to store items.

You need to provision Azure Cosmos DB. Which container name and item name should you use? Each correct answer presents part of the solutions.

A. collection
B. rows
C. graph
D. entities
E. table


* B & E
* A & B
* B & C
* C & D
* D & E


### Q38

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


### Q39

You develop data engineering solutions for a company. The company has on-premises Microsoft SQL Server databases at multiple locations.

The company must integrate data with Microsoft Power BI and Microsoft Azure Logic Apps. The solution must avoid single points of failure during connection and transfer to the cloud. The solution must also minimize latency.

You need to secure the transfer of data between on-premises databases and Microsoft Azure.

What should you do?

* Install a standalone on-premises Azure data gateway at each location
* Install an on-premises data gateway in personal mode at each location
* Install an Azure on-premises data gateway at the primary location
* Install an Azure on-premises data gateway as a cluster at each location


### Q40

You are a data engineer implementing a lambda architecture on Microsoft Azure. You use an open-source big data solution to collect, process, and maintain data. The analytical data store performs poorly.

You must implement a solution that meets the following requirements:

* Provide data warehousing
* Reduce ongoing management activities
* Deliver SQL query responses in less than one second

You need to create an HDInsight cluster to meet the requirements.

Which type of cluster should you create?


* Interactive Query
* Apache Hadoop
* Apache HBase
* Apache Spark