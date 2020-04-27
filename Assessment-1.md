### Question 1 & 2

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

### Question 5 & 6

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

### Question 7 & 8 & 9

You are implementing automatic tuning mode for Azure SQL databases.
Automatic tuning is configured as shown in the following table.

Option 		|	 Server Level 		|	 Database Level
--------------------------------------------------------------------------------
force plan 		Inherited 			 Inherited
create index 		Inherited 			 Inherited
drop index 		Inherited 			 Inherited
--------------------------------------------------------------------------------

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

### Question 10 & 11

You have a new Azure Data Factory environment.

You need to periodically analyze pipeline executions from the last 60 days to identify trends in execution duration's. 
The solution must use Azure Log Analytics to query the data and create charts.

For Storage location, Which diagnostic settings should you configure in Data Factory? 

* An Azure event hub
* An Azure Storage account
* Azure Cosmos DB ??
* Azure Log Analytic

For Log type which diagnostic settings should you configure in Data Factory? 

* ActivityRuns
* AllMetrics
* PipelineRuns ??
* TriggerRuns

### Question 12 & 13 & 14

You have a container named Sales in an Azure Cosmos DB database. Sales has 120 GB of data. Each entry in Sales has the following structure.

```
The partition key is set to the OrderId attribute.
{
OrderID : number ,
OrderDetailID : number,
ProductName : string
Other information that might vary ...
}
```

Users report that when they perform queries that retrieve data by **ProductName**, the queries take longer than expected to complete. You need to reduce the amount of time it takes to execute the problematic queries.

Solution: You change the partition key to include ProductName. Does this meet the goal?

* Yes ??
* No 

Solution: You create a lookup collection that uses ProductName as a partition key and OrderId as a value. Does this meet the goal?

* Yes ??
* No

Solution: You create a lookup collection that uses ProductName as a partition key. Does this meet the goal?

* Yes
* No ??

### Question 15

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

### Question 17

A company is planning to use Microsoft Azure Cosmos DB as the data store for an application. You have the following Azure CLI command:

```
az cosmosdb create -–name "cosmosdbdev1" –-resource-group "rgdev"
```

You need to minimize latency and expose the SQL API. How should you complete the command:
```
--default-consistency-level:
```

* strong
* session
* eventual
* bounded staleness ??

### Question 20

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

### Question 22

You need to ensure that Azure Data Factory pipelines can be deployed. 

How should you configure authentication for deployments? To answer, select the appropriate options in the answer choices.

* Service principal
* Kerberos
* Certificate-based
* Bearer Token ??

### Q23

You need to implement an Azure Data-bricks cluster that automatically connects to Azure Data Lake Storage Gen2 by using Azure Active Directory (Azure AD) integration.

How should you configure the new cluster by Advance option to enable?

To answer, select the appropriate options in the answer area.

* Azure Data Lake storage Gen1 Credential passthrough
* Table Access Control ??

### Q24

You are implementing Azure Stream Analytics functions.

Which windowing function should you use for each requirement? To answer, select the appropriate options in the answer area.

Segment the data stream to produce an output only when an event occurs:

* Hopping
* Session ??
* Sliding
* Tumbling

### Q25

You are implementing Azure Stream Analytics functions.

Segment the data stream into distinct time segment that repeat but do not overlap :

Which windowing function should you use for requirement? 

To answer, select the appropriate options in the answer area.

* Hopping ??
* Session
* Sliding
* Tumbling

### Q26

A company plans to develop solutions to perform batch processing of multiple sets of geospatial data.

You need to implement the solutions.

Which Azure services should you use for Use a web browser to run interactive queries and batch processes? 

To answer, select the appropriate configuration in the answer area.

* HDInsights Tools for Visual Studio
* Hive View ??
* HDInsights REST API
* Azure Powershell

### Q27
A company plans to use Platform-as-a-Service (PaaS) to create the new data pipeline process. The process must meet the following requirements:

* **Ingest**:
  * Access multiple data sources.
  * Provide the ability to orchestrate workflow.
  * Provide the capability to run SQL Server Integration Services packages.

* **Store**:
  * Optimize storage for big data workloads
  * Provide encryption of data at rest.
  * Operate with no size limits.

* **Prepare and Train**:

  * Provide a fully-managed and interactive workspace for exploration and visualization.
  * Provide the ability to program in R, SQL, Python, Scala, and Java.
  * Provide seamless user authentication with Azure Active Directory.

* **Model & Serve**:

  * Implement native columnar storage.
  * Support for the SQL language.
  * Provide support for structured streaming.

You need to build the data integration pipeline.

Which technologies should you use for Model & Serve? 

* HDInsight Apache Kafka cluster
* Azure SQL Data Warehouse ??
* Azure Data Lake storage

Which technologies should you use for Prepare and Train?

* HDInsight Apache Spark cluster
* Azure Databricks ??
* HDInsights Apache Storm cluster

Which technologies should you use for Ingest? 

* logic apps
* Azure Data Factory ??
* Azure Automation

### Q30

You develop data engineering solutions for a company.

You need to ingest and visualize real-time Twitter data by using Microsoft Azure.

Which three technologies should you use? Each correct answer presents part of the solution.

A. Event Grid topic
B. Azure Stream Analytics Job that queries Twitter data from an Event Hub
C. Azure Stream Analytics Job that queries Twitter data from an Event Grid
D. Logic App that sends Twitter posts which have target keywords to Azure
E. Event Grid subscription
F. Event Hub instance

* Option B,Option D and Option F ??
* Option A,Option B and Option C
* Option A,Option D and Option F
* Option E,Option D and Option F

### Q31

You are designing a new Lambda architecture on Microsoft Azure.

The real-time processing layer must meet the following requirements:

* **Ingestion**:

  * Receive millions of events per second
  * Act as a fully managed Platform-as-a-Service (PaaS) solution
  * Integrate with Azure Functions

* **Stream processing**:

  * Process on a per-job basis
  * Provide seamless connectivity with Azure services
  * Use a SQL-based query language

* **Analytical data store**:

  * Act as a managed service
  * Use a document store
  * Provide data encryption at rest

You need to identify the correct technologies to build the Lambda architecture using minimal effort. Which technologies should you use for Ingestion? 

* HDInsight Kafka
* Azure Event Hubs ??
* HDInsight storm
* HDInsight spark

### Q32

A company runs Microsoft Dynamics CRM with Microsoft SQL Server on-premises. SQL Server Integration Services (SSIS) packages extract data from Dynamics CRM APIs, and load the data into a SQL Server data warehouse.

The datacenter is running out of capacity. Because of the network configuration, you must extract on premises data to the cloud over https. You cannot open any additional ports. The solution must implement the least amount of effort.

You need to create the pipeline system.

Which component should you use to Load SQL datawarehouse?:

* self-hosted integration runtime
* Azure-SSIS integration runtime ??
* Azure integration runtime
* Source

Which component should you use for Extract Sql data on-premises? 

* self-hosted integration runtime
* Azure-SSIS integration runtime
* Azure integration runtime
* Source ??

### Q36

You need to provision the polling data storage account.

How should you configure the storage account? To answer, select the appropriate Configuration Value to the correct Setting. Each Configuration Value may be used once, more than once, or not at all. You may need to select the content.

Account type :

* LRS
* GRS
* RA-GRS
* Storage
* StorageV2 ??

### Q37

You are developing a solution using a Lambda architecture on Microsoft Azure.

The data at rest layer must meet the following requirements:

* **Data storage**:

  * Serve as a repository for high volumes of large files in various formats.
  * Implement optimized storage for big data analytics workloads.
  * Ensure that data can be organized using a hierarchical structure.

* **Batch processing**:

  * Use a managed solution for in-memory computation processing.
  * Natively support Scala, Python, and R programming languages.
  * Provide the ability to resize and terminate the cluster automatically.

* **Analytical data store**:

  * Support parallel processing.
  * Use columnar storage.
  * Support SQL-based languages.

You need to identify the correct technologies to build the Lambda architecture.

For Analytical data store Which technologies should you use?

* HDInsight Hbase
* Azure SQL Data Warehouse ??
* Azure Analysis Services
* Azure Cosmos DB

Which technologies should you use for data storage?

* Azure SQL Database
* Azure Blob Storage
* Azure Cosmos DB
* Azure Data Lake Store ??

### Q39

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

* Azure SQL Database elastic pools ??
* Azure SQL Database premium 
* Azure SQL Database Managed Instance
* Azure SQL Database Hyperscale

### Q40

You are a data engineer. You are designing a Hadoop Distributed File System (HDFS) architecture. You plan to use Microsoft Azure Data Lake as a data storage repository.

You must provision the repository with a resilient data schema. 
You need to ensure the resiliency of the Azure Data Lake Storage. 

Where should you use Perform block creation, deletion and replication? 

* DataNode
* NameNode ??

Where should you use for Provide data access to clients? 

* DataNode
* NameNode ??

### Q42

You manage a Microsoft Azure SQL Data Warehouse Gen2.

Users report slow performance when they run commonly used queries. Users do not report performance changes for infrequently used queries.

You need to monitor resource utilization to determine the source of the performance issues.

Which metric should you monitor?

* Cache used percentage  ??
* Local tempdb percentage
* DWU percentage
* CPU percentage
* Data IO percentage

### Q43

You manage a process that performs analysis of daily web traffic logs on an HDInsight cluster. Each of the 250 web servers generates approximately 10 megabytes (MB) of log data each day. All log data is stored in a single folder in Microsoft Azure Data Lake Storage Gen 2.

You need to improve the performance of the process.

Which two changes should you make?

A. Combine the daily log files for all servers into one file
B. Increase the value of the mapreduce.map.memory parameter
C. Move the log files into folders so that each day’s logs are in their own folder
D. Increase the number of worker nodes
E. Increase the value of the hive.tez.container.size parameter

* AC
* AB
* BC
* CD ??

### Q44

You develop data engineering solutions for a company.

A project requires the deployment of resources to Microsoft Azure for batch data processing on Azure HDInsight. Batch processing will run daily and must:

  * Scale to minimize costs
  * Be monitored for cluster performance

You need to recommend a tool that will monitor clusters and provide information to suggest how to scale.

Solution: Monitor clusters by using Azure Log Analytics and HDInsight cluster management solutions.

Does the solution meet the goal?

* Yes ??
* No

### Q45

You need to configure data encryption for external applications.

Solution:

1. Access the Always Encrypted Wizard in SQL Server Management Studio
2. Select the column to be encrypted
3. Set the encryption type to Deterministic
4. Configure the master key to use the Azure Key Vault
5. Validate configuration results and deploy the solution

Does the solution meet the goal?

* Yes ??
* No

### Q46

You need to develop a pipeline for processing data. The pipeline must meet the following requirements:

  * Scale up and down resources for cost reduction
  * Use an in-memory data processing engine to speed up ETL and machine learning operations.
  * Use streaming capabilities
  * Provide the ability to code in SQL, Python, Scala, and R
  * Integrate workspace collaboration with Git


What should you use?

* HDInsight Spark Cluster ??
* Azure Stream Analytics
* HDInsight Hadoop Cluster
* Azure SQL Data Warehouse
* HDInsight Kafka Cluster
* HDInsight Storm Cluster

### Q47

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

### Q49

You have an Azure SQL database named DB1 that contains a table named ```Table1```. ```Table1``` has a field named ```Customer_ID``` that is ```varchar(22)```.

You need to implement masking for the ```Customer_ID``` field to meet the following requirements:

  * The first two prefix characters must be exposed.
  * The last four prefix characters must be exposed.
  * All other characters must be masked.

Solution: You implement data masking and use a credit card function mask.

Does this meet the goal?

* Yes
* No ??

### 50

A company manages several on-premises Microsoft SQL Server databases.

You need to migrate the databases to Microsoft Azure by using a backup process of Microsoft SQL Server.

Which data technology should you use?

* Azure SQL Database single database
* Azure SQL Data Warehouse
* Azure Cosmos DB
* Azure SQL Database Managed Instance ??