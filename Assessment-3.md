### Q1

Your company uses Microsoft Azure SQL Database configured with Elastic pools. You use Elastic Database jobs to run queries across all databases in the pool.

You need to analyze, troubleshoot, and report on components responsible for running Elastic Database jobs.

You need to determine the component responsible for running job service tasks.

Which components should you use for each Elastic pool job services task?

Execution results and diagnostics:

* Control Database
* Azure Service Bus
* Azure Storage
* Job Service ??

### Q2

A company is planning to use Microsoft Azure Cosmos DB as the data store for an application. You have the following Azure CLI command: ```az cosmosdb create -–name "cosmosdbdev1" –-resource-group "rgdev"```

You need to minimize latency and expose the SQL API. 

How should you complete the command  ```"--default-consistency-level:"``` ?

To answer, select the appropriate options in the answer area.

* strong ??
* session
* eventual
* bounded staleness

### Q3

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

### Q4

You need to ensure that Azure Data Factory pipelines can be deployed. 

How should you configure authorization for deployments? 

To answer, select the appropriate options in the answer choices.


* RBAC
* DAC
* MAC
* Claims

### Q8
You need to implement an Azure Data-bricks cluster that automatically connects to Azure Data Lake Storage Gen2 by using Azure Active Directory (Azure AD) integration.

How should you configure the new cluster by Advance option to enable ?

To answer, select the appropriate options in the answer area.


* Azure Data Lake storage Gen1 Credential passthrough ??
* Table Access Control

### Q9

You need to implement an Azure Data-bricks cluster that automatically connects to Azure Data Lake Storage Gen2 by using Azure Active Directory (Azure AD) integration.

How should you configure the new cluster by Cluster mode?

* High Concurrency
* Premium ??
* standard

### Q10

You are implementing Azure Stream Analytics functions.

Segment the data stream into distinct time segment that repeat and can overlap :

Which windowing function should you use for above requirement? 

* Hopping
* Session
* Sliding
* Tumbling

### Q11

A company plans to develop solutions to perform batch processing of multiple sets of geospatial data.

You need to implement the solutions.

Which Azure services should you use for Use a web browser to run interactive queries and batch processes? 

* HDInsights Tools for Visual Studio
* Hive View ??
* HDInsights REST API
* Azure Powershell

### Q12

A company plans to develop solutions to perform batch processing of multiple sets of geospatial data.

You need to implement the solutions.

Which Azure services should you use to use a native client application to run interactive queries and batch processes? 

* HDInsights Tools for Visual Studio ??
* Hive View
* HDInsights REST API
* Azure Data Factory


### Q13

You are designing a new Lambda architecture on Microsoft Azure.

The real-time processing layer must meet the following requirements:

Ingestion:

* Receive millions of events per second
* Act as a fully managed Platform-as-a-Service (PaaS) solution
* Integrate with Azure Functions

Stream processing:

* Process on a per-job basis
* Provide seamless connectivity with Azure services
* Use a SQL-based query language

Analytical data store:

* Act as a managed service
* Use a document store
* Provide data encryption at rest

You need to identify the correct technologies to build the Lambda architecture using minimal effort. Which technologies should you use for Ingestion? 

* HDInsight Kafka
* Azure Event Hubs
* HDInsight storm
* HDInsight spark


### Q14 

A company runs Microsoft Dynamics CRM with Microsoft SQL Server on-premises. SQL Server Integration Services (SSIS) packages extract data from Dynamics CRM APIs, and load the data into a SQL Server data warehouse.

The datacenter is running out of capacity. Because of the network configuration, you must extract on premises data to the cloud over https. You cannot open any additional ports. The solution must implement the least amount of effort.

You need to create the pipeline system.

Which component should you use?

Load SQL datawarehouse:

* self-hosted integration runtime
* Azure-SSIS integration runtime ??
* Azure integration runtime
* Source

### Q15

A company runs Microsoft Dynamics CRM with Microsoft SQL Server on-premises. SQL Server Integration Services (SSIS) packages extract data from Dynamics CRM APIs, and load the data into a SQL Server data warehouse.

The datacenter is running out of capacity. Because of the network configuration, you must extract on premises data to the cloud over https. You cannot open any additional ports. The solution must implement the least amount of effort.

You need to create the pipeline system.

Which component should you use for Extract Sql data on-premises? 

* self-hosted integration runtime
* Azure-SSIS integration runtime
* Azure integration runtime ??
* Source

### Q23

You need to provision the polling data storage account.

How should you configure the storage account? 

To answer, select the appropriate Configuration Value to the correct Setting. Each Configuration Value may be used once, more than once, or not at all. You may need to select the content.


Replication type :

* LRS
* GRS
* RA-GRS
* Storage
* StorageV2

### Q24

You are developing a solution using a Lambda architecture on Microsoft Azure.

The data at rest layer must meet the following requirements:

Data storage:

* Serve as a repository for high volumes of large files in various formats.
* Implement optimized storage for big data analytics workloads.
* Ensure that data can be organized using a hierarchical structure.

Batch processing:

* Use a managed solution for in-memory computation processing.
* Natively support Scala, Python, and R programming languages.
* Provide the ability to resize and terminate the cluster automatically.

Analytical data store:

* Support parallel processing.
* Use columnar storage.
* Support SQL-based languages.


You need to identify the correct technologies to build the Lambda architecture.

For Analytical data store Which technologies should you use? To answer, select the appropriate options in the answer area.

* HDInsight Hbase
* Azure SQL Data Warehouse
* Azure Analysis Services
* Azure Cosmos DB ??

For Batch Processing, Which technologies should you use? 

* HDInsight Spark ??
* HDInsight Hadoop
* Azure Databricks
* HDInsight Interactive Query

Which technologies should you use for data storage? 

* Azure SQL Database
* Azure Blob Storage
* Azure Cosmos DB ??
* Azure Data Lake Store

### Q27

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

### Q28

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

### Q29

Which two metrics should you use to identify the appropriate RU/s for the telemetry data? Each correct answer presents part of the solution.

A. Number of requests
B. Number of requests exceeded capacity
C. End to end observed read latency at the 99th percentile
D. Session consistency
E. Data + Index storage consumed
F. Avg Troughput/s

* AE
* AB
* BC
* CD

### Q30

You are monitoring the Data Factory pipeline that runs from Cosmos DB to SQL Database for Race Central.

You discover that the job takes 45 minutes to run.

What should you do to improve the performance of the job?


* Decrease parallelism for the copy activities.
* Increase that data integration units.
* Configure the copy activities to use staged copy.
* Configure the copy activities to perform compression.

### Q31

You manage a solution that uses Azure HDInsight clusters.

You need to implement a solution to monitor cluster performance and status.

Which technology should you use?

* Azure HDInsight .NET SDK
* Azure HDInsight REST API
* Ambari REST API
* Azure Log Analytics
* Ambari Web UI

### Q32

You develop data engineering solutions for a company.

A project requires the deployment of resources to Microsoft Azure for batch data processing on Azure HDInsight. Batch processing will run daily and must:

* Scale to minimize costs
* Be monitored for cluster performance

You need to recommend a tool that will monitor clusters and provide information to suggest how to scale.

Solution: Download Azure HDInsight cluster logs by using Azure PowerShell.

Does the solution meet the goal?

* Yes
* No

### Q33

You develop data engineering solutions for a company.

A project requires the deployment of resources to Microsoft Azure for batch data processing on Azure HDInsight. Batch processing will run daily and must:

* Scale to minimize costs
* Be monitored for cluster performance

You need to recommend a tool that will monitor clusters and provide information to suggest how to scale.

Solution: Monitor cluster load using the Ambari Web UI.

Does the solution meet the goal?

* Yes
* No

#### Q34

You need to configure data encryption for external applications.

Solution:

1. Access the Always Encrypted Wizard in SQL Server Management Studio
2. Select the column to be encrypted
3. Set the encryption type to Deterministic
4. Configure the master key to use the Azure Key Vault
5. Validate configuration results and deploy the solution

Does the solution meet the goal?

* Yes
* No

### Q35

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


### Q38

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


### Q39

You have a new Azure Data Factory environment.

You need to periodically analyze pipeline executions from the last 60 days to identify trends in execution duration's. 
The solution must use Azure Log Analytics to query the data and create charts.

For Storage location, Which diagnostic settings should you configure in Data Factory? 
To answer, select the appropriate options in the answer area.


* An Azure event hub
* An Azure Storage account
* Azure Cosmos DB
* Azure Log Analytic

### Q40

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


Users report that when they perform queries that retrieve data by ProductName, the queries take longer than expected to complete.

You need to reduce the amount of time it takes to execute the problematic queries.

Solution: You create a lookup collection that uses ProductName as a partition key and OrderId as a value.

Does this meet the goal?

* Yes
* No