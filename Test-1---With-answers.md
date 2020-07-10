### Q1

You are a data engineer implementing a lambda architecture on Microsoft Azure. You use an open-source big data solution to collect, process, and maintain data. The analytical data store performs poorly.

You must implement a solution that meets the following requirements:
* Provide data warehousing
* Reduce ongoing management activities
* Deliver SQL query responses in less than one second

You need to create an HDInsight cluster to meet the requirements.

Which type of cluster should you create?

A. Interactive Query<br>
B. Apache Hadoop<br>
C. Apache HBase<br>
D. Apache Spark<br>

Answer
D

### Q2

You develop data engineering solutions for a company. You must migrate data from Microsoft Azure Blob storage to an Azure SQL Data Warehouse for further transformation. You need to implement the solution.

Which four actions should you perform in sequence? To answer, move the appropriate actions from the list of actions to the answer area and arrange them in the correct order.

* Provision an Azure SQL Data Warehouse instance
* Connect to the Blob storage container by using SQL Server Management Studio
* Provision an Azure Blob storage container
* Run Transact-SQL statements to load data
* Connect to the Azure SQL Data Warehouse by using SQL Server Management Studio
* Build external tables by using Azure portal
* Build external tables by using SQK Server Management Studio

Answer

* Provision an Azure SQL Data Warehouse instance
* Connect to the Blob storage by using SQL Server Management Studio
* Build external tables by using SQL Server Management Studio
* Run Transact-SQL statements to load data

### Q3 

You develop data engineering solutions for a company. The company has on-premises Microsoft SQL Server databases at multiple locations.

The company must integrate data with Microsoft Power BI and Microsoft Azure Logic Apps. The solution must avoid single points of failure during connection and transfer to the cloud. The solution must also minimize latency.

You need to secure the transfer of data between on-premises databases and Microsoft Azure.

What should you do?

A. Install a standalone on-premises Azure data gateway at each location<br>
B. Install an on-premises data gateway in personal mode at each location<br>
C. Install an Azure on-premises data gateway at the primary location<br>
D. Install an Azure on-premises data gateway as a cluster at each location<br>

Answer
D

### Q4

You are a data architect. The data engineering team needs to configure a synchronization of data between an on-premises Microsoft SQL Server database to Azure SQL Database.

Ad-hoc and reporting queries are being overutilized the on-premises production instance. The synchronization process must:

* Perform an initial data synchronization to Azure SQL Database with minimal downtime
* Perform bi-directional data synchronization after initial synchronization

You need to implement this synchronization solution.

Which synchronization method should you use?

A. transactional replication<br>
B. Data Migration Assistant (DMA)<br>
C. backup and restore<br>
D. SQL Server Agent job<br>
E. Azure SQL Data Sync<br>

Answer
E

### Q5

An application will use Microsoft Azure Cosmos DB as its data solution. The application will use the Cassandra API to support a column-based database type that uses containers to store items.

You need to provision Azure Cosmos DB. Which container name and item name should you use? Each correct answer presents part of the solutions.

A. collection<br>
B. rows<br>
C. graph<br>
D. entities<br>
E. table<br>

Answer
BE

### Q6

A company has a SaaS solution that uses Azure SQL Database with elastic pools. The solution contains a dedicated database for each customer organization. Customer organizations have peak usage at different periods during the year.

You need to implement the Azure SQL Database elastic pool to minimize cost.

Which option or options should you configure?

A. Number of transactions only
B. eDTUs per database only
C. Number of databases only
D. CPU usage only
E. eDTUs and max data size

Answer
E

### Q7

You are a data engineer. You are designing a Hadoop Distributed File System (HDFS) architecture. You plan to use Microsoft Azure Data Lake as a data storage repository.

You must provision the repository with a resilient data schema. You need to ensure the resiliency of the Azure Data Lake Storage. What should you use? To answer, select the appropriate options in the answer area.

NOTE: Each correct selection is worth one point.

Hot Area:

**Provide data access to client**<br>
* DataNode
* NameNode

**Run operations on files and directories of the file system**<br>
* DataNode
* NameNode

**Perform block creation, deletion and replication**<br>
* DataNode
* NameNode

Answer [What I believe, not clear in exam]

**Provide data access to client**<br>
* DataNode - Yes
* NameNode - 

**Run operations on files and directories of the file system**<br>
* DataNode - 
* NameNode - Yes

**Perform block creation, deletion and replication**<br>
* DataNode - 
* NameNode - Yes

### Q8

You are developing the data platform for a global retail company. The company operates during normal working hours in each region. The analytical database is used once a week for building sales projections.

Each region maintains its own private virtual network

Building the sales projections is very resource intensive. It generates more than 20 terabytes (TB) of data.

Microsoft Azure SQL Databases must be provisioned.
* Database provisioning must maximize performance and minimize cost
* The daily sales for each region must be stored in an Azure SQL Database instance
* Once a day, the data for all regions must be loaded in an analytical Azure SQL Database instance

You need to provision Azure SQL database instances.

How should you provision the database instances? Each Azure SQL product may be used once, more than once, or not at all. 

**Azure SQL products**<br>
* Azure SQL Database elastic pools
* Azure SQL Database Premium
* Azure SQL Database Managed Instance
* Azure SQL Database Hyperscale

**Database area**<br>
* Daily Sales
* Weekly Analysis


Answer
* Daily Sales => Azure SQL Database elastic pools [Because of requirement: maximize performance and minimize cost]
* Weekly Analysis => Azure SQL Database Hyperscale [Since it will receive a big peak once per week]

### Q9

A company manages several on-premises Microsoft SQL Server databases

You need to migrate the databases to Microsoft Azure by using a backup process of Microsoft SQL Server.

Which data technology should you use?

A. Azure SQL Database single database
B. Azure SQL Data Warehouse
C. Azure Cosmos DB
D. Azure SQL Database Managed Instance

Answer
D

### Q10

The data engineering team manages Azure HDInsight clusters. The team spends a large amount of time creating and destroying clusters daily because most of the data pipeline process runs in minutes.

You need to implement a solution that deploys multiple HDInsight clusters with minimal effort.

What should you implement?

A. Azure Databricks<br>
B. Azure Traffic Manager<br>
C. Azure Resource Manager templates<br>
D. Ambari web user interface<br>

Answer
C

### Q11

You are the data engineer for your company. An application uses a NoSQL database to store data. The database uses the key-value and wide-column NoSQL database type.

Developers need to access data in the database using an API.

You need to determine which API to use for the database model and type.

Which two APIs should you use? Each correct answer presents a complete solution.

A. Table API<br>
B. MongoDB API<br>
C. Gremlin API<br>
D. SQL API<br>
E. Cassandra API<br>

Answer
B [MongoDB document database, accepts key-value]
E [Cassandra accepts wide-column models]

### Q12

A company is designing a hybrid solution to synchronize data and on-premises Microsoft SQL Server database to Azure SQL Database.

You must perform an assessment of databases to determine whether data will move without compatibility issues. You need to perform the assessment.

Which tool should you use?

A. SQL Server Migration Assistant (SSMA)<br>
B. Microsoft Assessment and Planning Toolkit<br>
C. SQL Vulnerability Assessment (VA)<br>
D. Azure SQL Data Sync<br>
E. Data Migration Assistant (DMA)<br>

Answer
E

### Q13

You manage a financial computation data analysis process. Microsoft Azure virtual machines (VMs) run the process in daily jobs, and store the results in virtual hard drives (VHDs)

The VMs product results using data from the previous day and store the results in a snapshot of the VHD. When a new month begins, a process creates a new VHD.

You must implement the following data retention requirements:

* Daily results must be kept for 90 days
* Data for the current year must be available for weekly reports
* Data from the previous 10 years must be stored for auditing purposes
* Data required for an audit must be produced within 10 days of a request.

You need to enforce the data retention requirements while minimizing cost.

How should you configure the lifecycle policy? To answer, drag the appropriate JSON segments to the correct locations. Each JSON segment may be used once, more than once, or not at all.

Select and Place:

* ```delete```
* ```blockBlob```
* ```baseBloc```
* ```snapshot```
* ```tierToCool```
* ```tierToArchive```

```json
{
	"version": "0.5",
	"rules": [
	{
		"name":"dataRetention",
		"type":"Lifecycle",
		"definition":{
			"actions"{
				"___________":{
					"___________":{"daysAlterModificationGreaterThan":365},
					"___________":{"daysAlterModificationGreaterThan":3650}
				},
				"___________":{
					"___________":{"daysAfterCreationGreaterThan":90}
				}
			}
		}
	}]
}
```

Answer

**Notes**
* Data you don't need to retain -> You delete it
* Daily data (```snapshots```) you need to keep you send to ```tierToCool```
* Data which can be query from time to time and you have some margin to extract, for example some days or a week you send to ```tierToArchive```

```json
{
	"version": "0.5",
	"rules": [
	{
		"name":"dataRetention",
		"type":"Lifecycle",
		"definition":{
			"actions"{
				"baseBlob":{
					"tierToArchive":{"daysAlterModificationGreaterThan":365},
					"delete":{"daysAlterModificationGreaterThan":3650}
				},
				"snapshot":{
					"tierToCool":{"daysAfterCreationGreaterThan":90}
				}
			}
		}
	}]
}
```

### Q14

A company plans to use Azure SQL Database to support a mission-critical application.

The application must be highly available without performance degradation during maintenance windows.

You need to implement the solution.

Which three technologies should you implement? Each correct answer presents part of the solution.

NOTE: Each correct selection is worth one point.

A. Premium service tier<br>
B. Virtual machine Scale Sets<br>
C. Basic service tier<br>
D. SQL Data Sync<br>
E. Always On availability groups<br>
F. Zone-redundant configuration<br>

Answer
AEF

### Q15

A company plans to use Azure Storage for file storage purposes. Compliance rules require:

* A single storage account to store all operations including reads, writes and deletes
* Retention of an on-premises copy of historical operations

You need to configure the storage account.

Which two actions should you perform? 

A. Configure the storage account to log read, write and delete operations for service type Blob<br>
B. Use the AzCopy tool to download log data from $logs/blob<br>
C. Configure the storage account to log read, write and delete operations for service-type table<br>
D. Use the storage client to download log data from $logs/table<br>
E. Configure the storage account to log read, write and delete operations for service type queue<br>

Answer:
AB [Since we are talking about files]

### Q16

You are developing a solution to visualize multiple terabytes of geospatial data.

The solution has the following requirements:

* Data must be encrypted.
* Data must be accessible by multiple resources on Microsoft Azure.

You need to provision storage for the solution.

Which four actions should you perform in sequence? 

**Actions**<br>
* Enable encryption on the Azure Data Lake using the Azure portal
* Add an access policy for the new Azure Data Lake account to the key storage container
* Create a new Azure Data Lake Storage account with Azure Data Lake management encryption keys
* Select and configure an encryption key storage container
* Create a new Azure Data Lake Storage account with Azure Key Vault managed encryption keys
* Create a new Azure Data Lake Storage account with encryption disabled

Answer<br>
* Create a new Azure Data Lake Storage account with Azure Key Vault managed encryption keys
* Select and configure an encryption key storage container
* Add an access policy for the new Azure Data Lake account to the key storage container
* Enable encryption on the Azure Data Lake using the Azure portal

### Q17

You are developing a data engineering solution for a company. The solution will store a large set of key-value pair data by using Microsoft Azure Cosmos DB.

The solution has the following requirements:

* Data must be partitioned into multiple containers.
* Data containers must be configured separately.
* Data must be accessible from applications hosted around the world.
* The solution must minimize latency.

You need to provision Azure Cosmos DB.

A. Cosmos account-level throughput.<br>
B. Provision an Azure Cosmos DB account with the Azure Table API. Enable geo-redundancy.<br>
C. Configure table-level throughput.<br>
D. Replicate the data globally by manually adding regions to the Azure Cosmos DB account.<br>
E. Provision an Azure Cosmos DB account with the Azure Table API. Enable multi-region writes.<br>

Answer
E

### Q18

A company has a SaaS solution that uses Azure SQL Database with elastic pools. The solution will have a dedicated database for each customer organization. Customer organizations have peak usage at different periods during the year.

Which two factors affect your costs when sizing the Azure SQL Database elastic pools? 

A. maximum data size<br>
B. number of databases<br>
C. eDTUs consumption<br>
D. number of read operations<br>
E. number of transactions<br>

Answer
AC

### Q19

You are developing a solution using a Lambda architecture on Microsoft Azure.

The data at rest layer must meet the following requirements:

<u>Data storage:</u>
* Serve as a repository for high volumes of large files in various formats.
* Implement optimized storage for big data analytics workloads.
* Ensure that data can be organized using a hierarchical structure.

<u>Batch processing:</u>
* Use a managed solution for in-memory computation processing.
* Natively support Scala, Python, and R programming languages.
* Provide the ability to resize and terminate the cluster automatically.

<u>Analytical data store:</u>
* Support parallel processing.
* Use columnar storage.
* Support SQL-based languages.

You need to identify the correct technologies to build the Lambda architecture.

**<u>Data storage:</u>**
* Azure SQL Database
* Azure Blob Storage
* Azure Cosmos DB
* Azure Data Lake Store

**<u>Batch Processing</u>**
* HDInsight Spark
* HDInsight Hadoop
* Azure Databricks
* HDInsight Interactive Query

**<u>Analytical data store</u>**
* HDInsight HBase
* Azure SQL Data Warehouse
* Azure Analysis Services
* Azure Cosmos DB

Answer:
* **Data storage**: Azure Data Lake Store
* **Batch Processing**: HDInsight Spark
* **Analytical data store**: Azure SQL Data Warehouse

### Q20 

Your company has on-premises Microsoft SQL Server instance.

The data engineering team plans to implement a process that copies data from the SQL Server instance to Azure Blob storage. The process must orchestrate and manage the data lifecycle.

You need to configure Azure Data Factory to connect to the SQL Server instance.

Which three actions should you perform in sequence? 

**<u>Actions</u>**
* Configure a linked service to connect to the SQL Server instance
* From the on-premises network, install and configure a self-hosted runtime
* From the SQL Server, backup the database and then copy the database to Azure Blob storage
* Deploy an Azure Data Factory
* From the SQL Server, create a database master key

Answer
* Deploy an Azure Data Factory
* From the on-premises network, install and configure a self-hosted runtime
* Configure a linked service to connect to the SQL Server instance

### Q21

A company runs Microsoft SQL Server in an on-premises virtual machine (VM).

You must migrate the database to Azure SQL Database. You synchronize users from Active Directory to Azure Active Directory (Azure AD).

You need to configure Azure SQL Database to use an Azure AD user as administrator.

What should you configure?

A. For each Azure SQL Database, set the Access Control to administrator.
B. For each Azure SQL Database server, set the Active Directory to administrator.
C. For each Azure SQL Database, set the Active Directory administrator role.
D. For each Azure SQL Database server, set the Access Control to administrator.

Answer
C

### Q22

You have an Azure SQL database named DB1 that contains a table named Table1. Table1 has a field named Customer_ID that is varchar(22).

You need to implement masking for the Customer_ID field to meet the following requirements:

* The first two prefix characters must be exposed.
* The last four prefix characters must be exposed.
* All other characters must be masked.

Solution: You implement data masking and use a ```credit card function mask```.

Does this meet the goal?

A. Yes<br>
B. No

Answer
B

### Q23

You have an Azure SQL database named DB1 that contains a table named Table1. Table1 has a field named Customer_ID that is varchar(22).

You need to implement masking for the Customer_ID field to meet the following requirements:

* The first two prefix characters must be exposed.
* The last four prefix characters must be exposed.
* All other characters must be masked.

Solution: You implement data masking and use an ```email function mask```.

Does this meet the goal?

A. Yes<br>
B. No

Correct
B

### Q24

You have an Azure SQL database named DB1 that contains a table named Table1. Table1 has a field named Customer_ID that is varchar(22).

You need to implement masking for the Customer_ID field to meet the following requirements:

* The first two prefix characters must be exposed.
* The last four prefix characters must be exposed.
* All other characters must be masked.

Solution: You implement data masking and use a ```random number function mask```.

Does this meet the goal?

A. Yes
B. No

Answer:
B

### Q25

You are responsible for providing access to an Azure Data Lake Storage Gen2 account.

Your user account has contributor access to the storage account, and you have the application ID access key.

You plan to use PolyBase to load data into Azure SQL data warehouse.

You need to configure PolyBase to connect the data warehouse to the storage account.

Which three components should you create in sequence?

**<u>Components</u>**
* a database encryption key
* an asymmetric key
* an external data source
* an external file format
* a database scoped credential

Answer
* a database scoped credential
* an external data source
* an external file format

### Q26

You plan to create a dimension table in Azure Data Warehouse that will be less than 1 GB.

You need to create the table to meet the following requirements:

* Provide the fastest query time.
* Minimize data movement.

Which type of table should you use?

A. hash distributed<br>
B. heap<br>
C. replicated<br>
D. round-robin<br>

Answer
D

### Q27

You have an Azure SQL data warehouse.

Using PolyBase, you create table named [Ext].[Items] to query Parquet files stored in Azure Data Lake Storage Gen2 without importing the data to the data warehouse.

The external table has three columns.

You discover that the Parquet files have a fourth column named ItemID.

Which command should you run to add the ItemID column to the external table?

A
```sql
DROP TABLE [ext].[items]
CREATE EXTERNAL TABLE [EXT].[ITEMS]
(
[itemid][INT] NULL,
[itemname] NVARCHAR(50) NULL,
[itemtype] NVARCHAR(20) NULL,
[itemdescription] NVARCHAR(250)
)WITH
(
LOCATION='/ITEM/',
DATA_SOURCE = AzureDataLakeStore,
FILE_FORMAT = PARQUET,
REJECT_TYPE = VALUE,
REJECT_TYPE = 0
);
```

B
```sql
ALTER EXTERNAL TABLE [ext].[items]
ADD [itemid] INT;
```

C
```sql
DROP EXTERNAL FILE FORMAT parquetfile1;
CREATE EXTERNAL FILE FORMAT parquetfile1
WITH (
FORMAT_TYPE = PARQUET,
DATA_COMPRESSION = 'org.apache.hadoop.io.compress.snappycodec'
);
```

D
```sql
ALTER TABLE [ext].[items]
ADD [itemid] INT
```

Answer
A

### Q28

You have a table named SalesFact in an Azure SQL data warehouse. SalesFact contains sales data from the past 36 months and has the following characteristics:

* Is partitioned by month
* Contains one billion rows
* Has clustered columnstore indexes

At the beginning of each month, you need to remove data SalesFact that is older than 36 months as quickly as possible

Which three actions should you perform in sequence in a stored procedure? 

**Actions**<br>
* Create an empty table named SalesFact_Work that has the same schema as SalesFact
* Drop the SalesFact_work table
* Copy the data to a new table by using CREATE TABLE AS SELECT (CTAS)
* Truncate the partition containing the stale data
* Switch the partition containing the stale data from SalesFact to SalesFact_Work
* Execute a DELETE statement where the value in the Data column is more than 35 months ago


Answer
* Create an empty table named SalesFact_Work that has the same schema as SalesFact
* Switch the partition containing the stale data from SalesFact to SalesFact_Work
* Drop the SalesFact_work table

### Q29

You plan to implement an Azure Cosmos DB database that will write 100,000 JSON every 24 hours. The database will be replicated to three regions. Only one region will be writable.

You need to select a consistency level for the database to meet the following requirements:

* Guarantee monotonic reads and writes within a session.
* Provide the fastest throughput.
* Provide the lowest latency.

Which consistency level should you select?

A. Strong
B. Bounded Staleness
C. Eventual
D. Session
E. Consistent Prefix

Answer
D

### Q30-Q31

**Background**<br>
Proseware, Inc, develops and manages a product named Poll Taker. The product is used for delivering public opinion polling and analysis.

Polling data comes from a variety of sources, including online surveys, house-to-house interviews, and booths at public events.

**Polling data**<br>
Polling data is stored in one of the two locations:

* An on-premises Microsoft SQL Server 2019 database named PollingData
* Azure Data Lake Gen 2

Data in Data Lake is queried by using PolyBase

**Poll metadata**<br>
Each poll has associated metadata with information about the poll including the date and number of respondents. The data is stored as JSON.

**Phone-based polling**

**Security**<br>
* Phone-based poll data must only be uploaded by authorized users from authorized devices
* Contractors must not have access to any polling data other than their own
* Access to polling data must set on a per-active directory user basis

**Data migration and loading**<br>
* All data migration processes must use Azure Data Factory
* All data migrations must run automatically during non-business hours
* Data migrations must be reliable and retry when needed

**Performance**<br>
After six months, raw polling data should be moved to a storage account. The storage must be available in the event of a regional disaster. The solution must minimize costs.

**Deployments**<br>
* All deployments must be performed by using Azure DevOps. Deployments must use templates used in multiple environments
* No credentials or secrets should be used during deployments

**Reliability**<br>
All services and processes must be resilient to a regional Azure outage.

**Monitoring**<br>
All Azure services must be monitored by using Azure Monitor. On-premises SQL Server performance must be monitored.

### Q30

You need to ensure that phone-based polling data can be analyzed in the PollingData database.

Which three actions should you perform in sequence? 

**Actions**<br>
* Parameterize deployment by using Azure Integration Runtime
* Configure an Azure Logic App to deploy the deployment artefact
* Configure Azure DevOps to deploy the deployment artefact
* Create a deployment artefact containing an extracted Azure Resource Manager template
* Parameterise deployment by using the Azure Resource Manager template parameter file
* Create a deployment artefact containing a SQL Server Integration Services (SSIS) package

Answer<br>
* Create a deployment artefact containing an extracted Azure Resource Manager template
* Parameterise deployment by using the Azure Resource Manager template parameter file
* Configure Azure DevOps to deploy the deployment artefact

### Q31

You need to provision the polling data storage account.

How should you configure the storage account? To answer, drag the appropriate Configuration Value to the correct Setting. Each Configuration Value may be used once, more than once, or not at all. You may need to drag the split bar between panes or scroll to view content.

**<u>Configuration values</u>**
* LRS
* GRS
* RA-GRS
* Storage
* StorageV2

**<u>Setting</u>**
* Account type: ________
* Replication type: __________

Answer
* Account type: StorageV2
* Replication type: RA-GRS