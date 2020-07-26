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


<details>
  <summary>Answer</summary>
  D
</details>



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

<details>
  <summary>Answer</summary>

  * Provision an Azure SQL Data Warehouse instance
  * Connect to the Blob storage by using SQL Server Management Studio
  * Build external tables by using SQL Server Management Studio
  * Run Transact-SQL statements to load data
</details>


### Q3 

You develop data engineering solutions for a company. The company has on-premises Microsoft SQL Server databases at multiple locations.

The company must integrate data with Microsoft Power BI and Microsoft Azure Logic Apps. The solution must avoid single points of failure during connection and transfer to the cloud. The solution must also minimize latency.

You need to secure the transfer of data between on-premises databases and Microsoft Azure.

What should you do?

A. Install a standalone on-premises Azure data gateway at each location<br>
B. Install an on-premises data gateway in personal mode at each location<br>
C. Install an Azure on-premises data gateway at the primary location<br>
D. Install an Azure on-premises data gateway as a cluster at each location<br>

<details>
  <summary>Answer</summary>
  D
</details>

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

<details>
  <summary>Answer</summary>
  E
</details>

### Q5

An application will use Microsoft Azure Cosmos DB as its data solution. The application will use the Cassandra API to support a column-based database type that uses containers to store items.

You need to provision Azure Cosmos DB. Which container name and item name should you use? Each correct answer presents part of the solutions.

A. collection<br>
B. rows<br>
C. graph<br>
D. entities<br>
E. table<br>

<details>
  <summary>Answer</summary>
  BE
</details>

### Q6

A company has a SaaS solution that uses Azure SQL Database with elastic pools. The solution contains a dedicated database for each customer organization. Customer organizations have peak usage at different periods during the year.

You need to implement the Azure SQL Database elastic pool to minimize cost.

Which option or options should you configure?

A. Number of transactions only
B. eDTUs per database only
C. Number of databases only
D. CPU usage only
E. eDTUs and max data size

<details>
  <summary>Answer</summary>
  E
</details>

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

<details>
  <summary>Answer</summary>

  * Daily Sales => Azure SQL Database elastic pools [Because of requirement: maximize performance and minimize cost]
  * Weekly Analysis => Azure SQL Database Hyperscale [Since it will receive a big peak once per week]
</details>


### Q9

A company manages several on-premises Microsoft SQL Server databases

You need to migrate the databases to Microsoft Azure by using a backup process of Microsoft SQL Server.

Which data technology should you use?

A. Azure SQL Database single database
B. Azure SQL Data Warehouse
C. Azure Cosmos DB
D. Azure SQL Database Managed Instance

<details>
  <summary>Answer</summary>
  D
</details>

### Q10

The data engineering team manages Azure HDInsight clusters. The team spends a large amount of time creating and destroying clusters daily because most of the data pipeline process runs in minutes.

You need to implement a solution that deploys multiple HDInsight clusters with minimal effort.

What should you implement?

A. Azure Databricks<br>
B. Azure Traffic Manager<br>
C. Azure Resource Manager templates<br>
D. Ambari web user interface<br>

<details>
  <summary>Answer</summary>
  C
</details>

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

<details>
  <summary>Answer</summary>

  * B [MongoDB document database, accepts key-value]
  * E [Cassandra accepts wide-column models]
</details>


### Q12

A company is designing a hybrid solution to synchronize data and on-premises Microsoft SQL Server database to Azure SQL Database.

You must perform an assessment of databases to determine whether data will move without compatibility issues. You need to perform the assessment.

Which tool should you use?

A. SQL Server Migration Assistant (SSMA)<br>
B. Microsoft Assessment and Planning Toolkit<br>
C. SQL Vulnerability Assessment (VA)<br>
D. Azure SQL Data Sync<br>
E. Data Migration Assistant (DMA)<br>

<details>
  <summary>Answer</summary>
  E
</details>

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

<details>
  <summary>Answer</summary>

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
</details>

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

<details>
  <summary>Answer</summary>
  AEF
</details>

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

<details>
  <summary>Answer</summary>
  AB [Since we are talking about files]
</details>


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

<details>
  <summary>Answer</summary>

  * Create a new Azure Data Lake Storage account with Azure Key Vault managed encryption keys
  * Select and configure an encryption key storage container
  * Add an access policy for the new Azure Data Lake account to the key storage container
  * Enable encryption on the Azure Data Lake using the Azure portal
</details>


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

<details>
  <summary>Answer</summary>
  E
</details>

### Q18

A company has a SaaS solution that uses Azure SQL Database with elastic pools. The solution will have a dedicated database for each customer organization. Customer organizations have peak usage at different periods during the year.

Which two factors affect your costs when sizing the Azure SQL Database elastic pools? 

A. maximum data size<br>
B. number of databases<br>
C. eDTUs consumption<br>
D. number of read operations<br>
E. number of transactions<br>

<details>
  <summary>Answer</summary>
  AC
</details>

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

<details>
  <summary>Answer</summary>

  * **Data storage**: Azure Data Lake Store
  * **Batch Processing**: HDInsight Spark
  * **Analytical data store**: Azure SQL Data Warehouse
</details>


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

<details>
  <summary>Answer</summary>

  * Deploy an Azure Data Factory
  * From the on-premises network, install and configure a self-hosted runtime
  * Configure a linked service to connect to the SQL Server instance
</details>


### Q21

A company runs Microsoft SQL Server in an on-premises virtual machine (VM).

You must migrate the database to Azure SQL Database. You synchronize users from Active Directory to Azure Active Directory (Azure AD).

You need to configure Azure SQL Database to use an Azure AD user as administrator.

What should you configure?

A. For each Azure SQL Database, set the Access Control to administrator.
B. For each Azure SQL Database server, set the Active Directory to administrator.
C. For each Azure SQL Database, set the Active Directory administrator role.
D. For each Azure SQL Database server, set the Access Control to administrator.

<details>
  <summary>Answer</summary>
  C
</details>

### Q22, Q23, Q24

You have an Azure SQL database named DB1 that contains a table named Table1. Table1 has a field named Customer_ID that is varchar(22).

You need to implement masking for the Customer_ID field to meet the following requirements:

* The first two prefix characters must be exposed.
* The last four prefix characters must be exposed.
* All other characters must be masked.

**Solution**: You implement data masking and use a ```credit card function mask```.

Does this meet the goal?

* Yes
* No

<details>
  <summary>Answer</summary>
  No
</details>

**Solution**: You implement data masking and use an ```email function mask```.

Does this meet the goal?

* Yes
* No

<details>
  <summary>Answer</summary>
  No
</details>

**Solution**: You implement data masking and use a ```random number function mask```.

Does this meet the goal?

* Yes
* No

<details>
  <summary>Answer</summary>
  No
</details>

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

<details>
  <summary>Answer</summary>

  * a database scoped credential
  * an external data source
  * an external file format
</details>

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

<details>
  <summary>Answer</summary>
  D
</details>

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

<details>
  <summary>Answer</summary>
  A
</details>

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

<details>
  <summary>Answer</summary>

  * Create an empty table named SalesFact_Work that has the same schema as SalesFact
  * Switch the partition containing the stale data from SalesFact to SalesFact_Work
  * Drop the SalesFact_work table
</details>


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

<details>
  <summary>Answer</summary>
  D
</details>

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

You need to ensure that phone-based polling data can be analyzed in the PollingData database.

Which three actions should you perform in sequence? 

**Actions**<br>
* Parameterize deployment by using Azure Integration Runtime
* Configure an Azure Logic App to deploy the deployment artefact
* Configure Azure DevOps to deploy the deployment artefact
* Create a deployment artefact containing an extracted Azure Resource Manager template
* Parameterise deployment by using the Azure Resource Manager template parameter file
* Create a deployment artefact containing a SQL Server Integration Services (SSIS) package

<details>
  <summary>Answer</summary>

  * Create a deployment artefact containing an extracted Azure Resource Manager template
  * Parameterise deployment by using the Azure Resource Manager template parameter file
  * Configure Azure DevOps to deploy the deployment artefact
</details>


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

<details>
  <summary>Answer</summary>

  * Account type: StorageV2
  * Replication type: RA-GRS
</details>


### Q32-Q33-Q34-Q35

**General Overview**<br>
Litware, Inc, is an international car racing and manufacturing company that has 1,000 employees. Most employees are located in Europe. The company supports racing teams that complete in a worldwide racing series.

**Physical Locations**<br>
Litware has two main locations: a main office in London, England, and a manufacturing plant in Berlin, Germany.

During each race weekend, 100 engineers set up a remote portable office by using a VPN to connect the datacentre in the London office. The portable office is set up and torn down in approximately 20 different countries each year.

**Existing environment**

**Race Central**<br>
During race weekends, Litware uses a primary application named Race Central. Each car has several sensors that send real-time telemetry data to the London datacentre. The data is used for real-time tracking of the cars.

Race Central also sends batch updates to an application named Mechanical Workflow by using Microsoft SQL Server Integration Services (SSIS).

The telemetry data is sent to a MongoDB database. A custom application then moves the data to databases in SQL Server 2017. The telemetry data in MongoDB has more than 500 attributes. The application changes the attribute names when the data is moved to SQL Server 2017.

The database structure contains both OLAP and OLTP databases.

**Mechanical Workflow**<br>
Mechanical Workflow is used to track changes and improvements made to the cars during their lifetime.

Currently, Mechanical Workflow runs on SQL Server 2017 as an OLAP system.

Mechanical Workflow has a named Table1 that is 1 TB. Large aggregations are performed on a single column of Table 1.

**<u>Requirements</u>**

**Planned Changes**

Litware is the process of rearchitecting its data estate to be hosted in Azure. The company plans to decommission the London datacentre and move all its applications to an Azure datacentre.

**Technical Requirements**<br>
Litware identifies the following technical requirements:

* Data collection for Race Central must be moved to Azure Cosmos DB and Azure SQL Database. The data must be written to the Azure datacentre closest to each race and must converge in the least amount of time.
* The query performance of Race Central must be stable, and the administrative time it takes to perform optimizations must be minimized.
* The datacentre for Mechanical Workflow must be moved to Azure SQL data Warehouse.
* Transparent data encryption (IDE) must be enabled on all data stores, whenever possible.
* An Azure Data Factory pipeline must be used to move data from Cosmos DB to SQL Database for Race Central. If the data load takes longer than 20 minutes, configuration changes must be made to Data Factory.
* The telemetry data must migrate toward a solution that is native to Azure.
* The telemetry data must be monitored for performance issues. You must adjust the Cosmos DB Request
* Units per second (RU/s) to maintain a performance SLA while minimizing the cost of the Ru/s.

**Data Masking Requirements**<br>
During rare weekends, visitors will be able to enter the remote portable offices. Litware is concerned that some proprietary information might be exposed. The company identifies the following data masking requirements for the Race Central data that will be stored in SQL Database:

* Only show the last four digits of the values in a column named SuspensionSprings.
* Only Show a zero value for the values in a column named ShockOilWeight.

### Q32

You need to build a solution to collect the telemetry data for Race Control.
What should you use?

**API:**<br>
* Cassandra
* Gremlin
* MongoDB
* SQL Table

**Consistency level:**<br>
* Eventual
* Session
* Strong

<details>
  <summary>Answer</summary>

  * API: SQL Table [Since the migration is to a SQL Database]
  * Consistency level: Strong [They want a stable solution]
</details>

### Q33

On which data store you configure TDE to meet the technical requirements?

A. Cosmos DB<br>
B. SQL Data Warehouse<br>
C. SQL Database<br>

<details>
  <summary>Answer</summary>
  B. SQL Data Warehouse
</details>

### Q34

You are building the data store solution for Mechanical Workflow.

How should you configure Table1?

**Table Type**:<br>
* Hash distributed
* Replicated
* Round-robin

**Index Type**:<br>
* Clustered
* Clustered columnstore
* Heap
* Non-clustered

<details>
  <summary>Answer</summary>

  [The Mechanical workflow has a 1TB table which suffers large aggregations **on a single column**]

  * Table Type: Hash distributed
  * Index Type: Clustered columnstore
</details>

### Q35

Which masking functions should you implement for each column to meet the data masking requirements?

**ShockOilWeight:**<br>
* Credit card
* Default
* Email
* Random number

**Suspension Springs**<br>
* Credit card
* Default
* Email
* Random number

<details>
  <summary>Answer</summary>
  * ShockOilWieght: Default
  * Suspension Springs: Credit card
</details>


### Q36

You develop a data ingestion process that will import data to a Microsoft Azure SQL Data Warehouse. The data to be ingested resides in parquet files stored in an Azure Data Lake Gen 2 storage account.

You need to load the data from the Azure Data Lake Gen 2 storage account into the Azure SQL Data Warehouse.

<u>Solution 1:</u><br>
1. Use Azure Data Factory to convert the parquet files to CSV files<br>
2. Create an external data source pointing to the Azure storage account<br>
3. Create an external file format and external table using the external data source<br>
4. Load the data using the INSERT…SELECT statement<br>

Does the solution meet the goal?<br>
* Yes
* No

<details>
  <summary>Answer</summary>
  No
</details>

<u>Solution 2:</u><br>
1. Create an external data source pointing to the Azure storage account<br>
2. Create an external file format and external table using the external data source<br>
3. Load the data using the INSERT…SELECT statement<br>

Does the solution meet the goal?
* Yes
* No

<details>
  <summary>Answer</summary>
  No
</details>


<u>Solution 3:</u><br>
1. Create an external data source pointing to the Azure storage account<br>
2. Create a workload group using the Azure storage account name as the pool name<br>
3. Load the data using the INSERT…SELECT statement<br>

Does the solution meet the goal?<br>
* Yes
* No

<details>
  <summary>Answer</summary>
  No
</details>

### Q37

You develop data engineering solutions for a company.

You must integrate the company’s on-premises Microsoft SQL Server data with Microsoft Azure SQL Database.
Data must be transformed incrementally.

You need to implement the data integration solution.

Which tool should you use to configure a pipeline to copy data?

A. Use the Copy Data tool with Blob storage linked service as the source<br>
B. Use Azure PowerShell with SQL Server linked service as a source<br>
C. Use Azure Data Factory UI with Blob storage linked service as a source<br>
D. Use the .NET Data Factory API with Blob storage linked service as the source<br>

<details>
  <summary>Answer</summary>
  C
</details>

### Q38

A company runs Microsoft Dynamics CRM with Microsoft SQL Server on-premises. SQL Server Integration Services (SSIS) packages extract data from Dynamics CRM APIs, and load the data into a SQL Server data warehouse.

The datacenter is running out of capacity. Because of the network configuration, you must extract on premises data to the cloud over https. You cannot open any additional ports. The solution must implement the least amount of effort.

You need to create the pipeline system. Which component should you use?

**Extract SQL data on-premises:**<br>
* Self-hosted integration runtime
* Azure-SSIS integration runtime
* Azure integration runtime
* Source

**Load SQL data warehouse**<br>
* Self-hosted integration runtime
* Azure-SSIS integration runtime
* Azure integration runtime
* Sink

<details>
  <summary>Answer</summary>

  * **Extract SQL data on-premises**: Source
  * **Load SQL data warehouse**: Self-hosted integration runtime
</details>

### Q39

You develop data engineering solutions for a company.

A project requires analysis of real-time Twitter feeds. Posts that contain specific keywords must be stored and processed on Microsoft Azure and then displayed by using Microsoft Power BI. You need to implement the solution.

Which five actions should you perform in sequence?

**Actions**<br>
* Create an HDInsight cluster with the Hadoop cluster type
* Create a Jupyter Notebook
* Run a job that uses the Spark Streaming API to ingest data from Twitter
* Create a Runbook
* Create an HDInsight cluster with the Spark cluster type
* Create a table
* Load the hvac table into Power BI Desktop

<details>
  <summary>Answer</summary>

  * Create an HDInsight cluster with the Spark cluster type
  * Create a Jupyter Notebook
  * Create a hvac table
  * Run a job that uses the Spark Streaming API to ingest data from Twitter
  * Load the hvac table into Power BI Desktop
</details>


### Q40

Your company manages on-premises Microsoft SQL Server pipelines by using a custom solution.

The data engineering team must implement a process to pull data from SQL Server and migrate it to Azure Blob storage. The process must orchestrate and manage the data lifecycle.

You need to configure Azure Data Factory to connect to the on-premises SQL Server database.

Which three actions should you perform in sequence?

**Actions**<br>
* Create an Azure Data Factory resource
* Configure a self-hosted integration runtime
* Create a virtual private network (VPN) connection from on-premises to Microsoft Azure
* Create a database master key on SQL Server
* Backup the database and send it Azure Blob storage
* Configure the on-premises SQL Server instance with an integration runtime

<details>
  <summary>Answer</summary>

  * Create a virtual private network (VPN) connection from on-premises to Microsoft Azure
  * Create an Azure Data Factory resource
  * Configure a self-hosted integration runtime
</details>


### Q41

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

You need to identify the correct technologies to build the Lambda architecture using minimal effort. Which technologies should you use? To answer, select the appropriate options in the answer area.

**Ingestion**<br>
* HDInsight Kafka
* Azure Event Hub
* HDInsight Storm
* HDInsight Spark

**Stream processing**<br>
* Azure Stream Analytics
* HDInsight with Spark Streaming
* Azure Cosmos DB Change Feed
* Azure Analysis Services

**Analytical Data Store**<br>
* Hive LLAP on HDInsight
* Azure Analysis Services
* Azure Cosmos DB
* SQL Data Warehouse

<details>
  <summary>Answer</summary>

  * **Ingestion**: Azure Event Hub
  * **Stream processing**: Azure Stream Analytics
  * **Analytical Data Store**: SQL Data Warehouse
</details>


### Q42

You develop data engineering solutions for a company.

You need to ingest and visualize real-time Twitter data by using Microsoft Azure.

Which three technologies should you use?

A. Event Grid topic<br>
B. Azure Stream Analytics Job that queries Twitter data from an Event Hub<br>
C. Azure Stream Analytics Job that queries Twitter data from an Event Grid<br>
D. Logic App that sends Twitter posts which have target keywords to Azure<br>
E. Event Grid subscription<br>
F. Event Hub instance<br>

<details>
  <summary>Answer</summary>

  * Event Hub instance
  * Logic App that sends Twitter posts which have target keywords to Azure
  * Azure Stream Analytics Job that queries Twitter data from an Event Hub
</details>


### Q43

Each day, company plans to store hundreds of files in Azure Blob Storage and Azure Data Lake Storage. The company uses the parquet format.

You must develop a pipeline that meets the following requirements:

* Process data every six hours
* Offer interactive data analysis capabilities
* Offer the ability to process data using solid-state drive (SSD) caching
* Use Directed Acyclic Graph(DAG) processing mechanisms
* Provide support for REST API calls to monitor processes
* Provide native support for Python
* Integrate with Microsoft Power BI

You need to select the appropriate data technology to implement the pipeline.

Which data technology should you implement?

A. Azure SQL Data Warehouse<br>
B. HDInsight Apache Storm cluster<br>
C. Azure Stream Analytics<br>
D. HDInsight Apache Hadoop cluster using MapReduce<br>
E. HDInsight Spark cluster<br>

<details>
  <summary>Answer</summary>
  B
</details>

### Q44

A company is deploying a service-based data environment. You are developing a solution to process this data.

The solution must meet the following requirements:

* Use an Azure HDInsight cluster for data ingestion from a relational database in a different cloud service
* Use an Azure Data Lake Storage account to store processed data
* Allow users to download processed data

You need to recommend technologies for the solution.

Which technologies should you use?

**Ingest**<br>
* RevoScaleR
* Apache Sqoop
* Apache DistCp
* Azure CLI

**Process**<br>
* Apache DistCp
* Apache Kafka
* C#
* Apache Hive

**Download**<br>
* Apache Sqoop
* MapReduce
* RevoScaleR
* Ambari Hive View

<details>
  <summary>Answer</summary>

  * **Ingest**: Apache Sqoop
  * **Process**: Apache Kafka
  * **Download**: Ambari Hive View
</details>

### Q45

A company uses Azure SQL Database to store sales transaction data. Field sales employees need an offline copy of the database that includes last year’s sales on their laptops when there is no internet connection available.

You need to create the offline export copy.

Which three options can you use? 

A. Export to a BACPAC file by using Azure Cloud Shell, and save the file to an Azure storage account<br>
B. Export to a BACPAC file by using SQL Server Management Studio. Save the file to an Azure storage account<br>
C. Export to a BACPAC file by using the Azure portal<br>
D. Export to a BACPAC file by using Azure PowerShell and save the file locally<br>
E. Export to a BACPAC file by using the SqlPackage utility<br>

<details>
  <summary>Answer</summary>

  * [B] Export to a BACPAC file by using SQL Server Management Studio. Save the file to an Azure storage account
  * [C] Export to a BACPAC file by using the Azure portal
  * [E] Export to a BACPAC file by using the SqlPackage utility
</details>

### Q46

You develop a data ingestion process that will import data to a Microsoft Azure SQL Data Warehouse. The data to be ingested resides in parquet files stored in an Azure Data Lake Gen 2 storage account.

You need to load the data from the Azure Data Lake Gen 2 storage account into the Azure SQL Data Warehouse.

Solution:<br>
1. Create an **external data source** pointing to the Azure Data Lake Gen 2 storage account<br>
2. Create an external file format and external table using the external data source<br>
3. Load the data using the ```CREATE TABLE AS SELECT``` statement<br>

Does the solution meet the goal?<br>
* Yes
* No

<details>
  <summary>Answer</summary>
  A
</details>

### Q47

You develop a data ingestion process that will import data to a Microsoft Azure SQL Data Warehouse. The data to be ingested resides in parquet files stored in an Azure Data Lake Gen 2 storage account.

You need to load the data from the Azure Data Lake Gen 2 storage account into the Azure SQL Data Warehouse.

Solution:<br>
1. Create a **remote service binding** pointing to the Azure Data Lake Gen 2 storage account<br>
2. Create an external file format and external table using the external data source<br>
3. Load the data using the CREATE TABLE AS SELECT statement<br>

Does the solution meet the goal?<br>
* Yes
* No

<details>
  <summary>Answer</summary>
  B
</details>

### Q48

You develop a data ingestion process that will import data to a Microsoft Azure SQL Data Warehouse. The data to be ingested resides in parquet files stored in an Azure Data Lake Gen 2 storage account.

You need to load the data from the Azure Data Lake Gen 2 storage account into the Azure SQL Data Warehouse.

Solution:<br>
1. Create an external data source pointing to the Azure storage account<br>
2. Create a workload group using the Azure storage account name as the pool name<br>
3. Load the data using the CREATE TABLE AS SELECT statement<br>

Does the solution meet the goal?<br>
* Yes
* No

<details>
  <summary>Answer</summary>
  No
</details>

### Q49 

You need to develop a pipeline for processing data. The pipeline must meet the following requirements:

* Scale up and down resources for cost reduction
* Use an in-memory data processing engine to speed up ETL and machine learning operations.
* Use streaming capabilities
* Provide the ability to code in SQL, Python, Scala, and R
* Integrate workspace collaboration with Git

What should you use?

A. HDInsight Spark Cluster<br>
B. Azure Stream Analytics<br>
C. HDInsight Hadoop Cluster<br>
D. Azure SQL Data Warehouse<br>
E. HDInsight Kafka Cluster<br>
F. HDInsight Storm Cluster<br>

<details>
  <summary>Answer</summary>
  A
</details>

### Q50

You implement an event processing solution using Microsoft Azure Stream Analytics.

The solution must meet the following requirements:<br>
* Ingest data from Blob storage<br>
* Analyze data in real time<br>
* Store processed data in Azure Cosmos DB<br>

Which three actions should you perform in sequence? 

**Actions**<br>
* Create a query statement with the ```ORDER BY``` clause
* Create a query statement with the ```SELECT INTO``` statement
* Configure Blob storage for a reference data JOIN clause
* Configure Azure Event Hub as input, select items with the ```TIMESTAMP BY``` clause
* Set up Cosmos DB as the output
* Configure Blob storage as input, select items with the ```TIMESTAMP BY``` clause

<details>
  <summary>Answer</summary>

  * Configure Blob storage as input, select items with the ```TIMESTAMP BY``` clause
  * Set up Cosmos DB as the output
  * Create a query statement with the ```SELECT INTO``` statement
</details>


### Q51

A company plans to use Platform-as-a-Service (PaaS) to create the new data pipeline process. The process must meet the following requirements:

**Ingest:**<br>
* Access multiple data sources.<br>
* Provide the ability to orchestrate workflow.<br>
* Provide the capability to run SQL Server Integration Services packages.<br>

**Store:**<br>
* Optimize storage for big data workloads
* Provide encryption of data at rest.
* Operate with no size limits.

**Prepare and Train:**<br>
* Provide a fully-managed and interactive workspace for exploration and visualization.
* Provide the ability to program in R, SQL, Python, Scala, and Java.
* Provide seamless user authentication with Azure Active Directory.

**Model & Serve:**<br>
* Implement native columnar storage.
* Support for the SQL language.
* Provide support for structured streaming.

You need to build the data integration pipeline.

Which technologies should you use?

**Ingest**<br>
* Logic apps
* Azure Data Factory
* Azure Automation

**Store**<br>
* Azure Data Lake Storage
* Azure Blob Storage
* Azure Files

**Prepare and Train**
* HDInsight Apache Spark cluster
* Azure Databricks
* HDInsight Apache Storm cluster

**Model and Server**<br>
* HDInsight Apache KAfka cluster
* Azure SQL Data Warehouse
* Azure Data Lake Storage

<details>
  <summary>Answer</summary>

  * **Ingest**: Azure Data Factory
  * **Store**: Azure Data Lake Storage
  * **Prepare and Train**: Azure Databricks
  * **Model and Server**: Azure SQL Data Warehouse
</details>


### Q52

A company plans to analyze a continuous flow of data from a social media platform by using Microsoft Azure Stream Analytics. The incoming data is formatted as one record per row.

You need to create the input stream.

How should you complete the REST API segment

<img src="/ignacio-alorre/MicrosoftAzure/blob/master/_img/test/test1.png" alt="test1" width="700"/>

<details>
  <summary>Answer</summary>

  * type: CSV
  * type: Microsoft.ServiceBus/EventHub
</details>


### Q53

Your company plans to create an event processing engine to handle streaming data from Twitter.

The data engineering team uses Azure Event Hubs to ingest the streaming data.

You need to implement a solution that uses Azure Databricks to receive the streaming data from the Azure Event Hubs.

Which three actions should you recommend be performed in sequence?

**Actions**<br>
* Create and configure a Notebook that consumes the streaming data
* Import data from Blob storage
* Use Environment variables to define the Apache Spark connection
* Configure an ODBC or JDBC Connector
* Deploy the Azure Databricks service
* Deploy a Spark cluster and then attach the required libraries to the cluster

<details>
  <summary>Answer</summary>

  * Deploy the Azure Databricks service
  * Deploy a Spark cluster and then attach the required libraries to the cluster
  * Create and configure a Notebook that consumes the streaming data
</details>


### Q54

A company plans to develop solutions to perform batch processing of multiple sets of geospatial data.

You need to implement the solutions.

Which Azure services should you use?

**Use a native client application to run interactive queries and batch processes**<u>
* HDInsight Tools for Visual Studio
* Hive View
* HDInsight REST API
* Azure Data Factory

**Use a web browser to run interactive queries and batch processes**<u>
* HDInsight Tools for Visual Studio
* Hive View
* HDInsight REST API
* Azure PowerShell

**Develop batch processing applications that use Azure HDInsight**<u>
* HDInsight Tools for Visual Studio
* Hive View
* HDInsight REST API
* NoSQL database

<details>
  <summary>Answer</summary>

  * **Use a native client application to run interactive queries and batch processes**: HDInsight Tools for Visual Studio 
  * **Use a web browser to run interactive queries and batch processes**: Hive View
  * **Develop batch processing applications that use Azure HDInsight**: HDInsight REST API
</details>

### Q55

You are creating a managed data warehouse solution on Microsoft Azure.

You must use PolyBase to retrieve data from Azure Blob storage that resides in parquet format and load the data into a large table called FactSalesOrderDetails.

You need to configure Azure SQL Data Warehouse to receive the data.

Which four actions should you perform in sequence? To answer, move the appropriate actions from the list of actions to the answer area and arrange them in the correct order.

**Actions**<br>
* Create an external file format to map the parquet files
* Load the data to a staging table
* Create the external table FactSalesOrderDetails
* Enable Transparent Data Encryption
* Create an external data source for Azure Blob
* Create a master key on database
* Configure PolyBase to use Azure Blob storage

<details>
  <summary>Answer</summary>

  * Create a master key on database
  * Create an external data source for Azure Blob
  * Create an external data source for Azure Blob
  * Create the external table FactSalesOrderDetails
</details>


### Q56

You develop data engineering solutions for a company.

You need to deploy a Microsoft Azure Stream Analytics job for an IoT solution. The solution must:

* Minimize latency.
* Minimize bandwidth usage between the job and IoT device.

Which four actions should you perform in sequence?

**Actions**<br>
* Configure routes
* Create an Azure Data Lake Storage container
* Create an IoT Hub and add the Azure Stream Analytics module to the IoT Hub namespace
* Create an Azure Stream Analytics edge job and configure job definition save location
* Create an Azure Stream Analytics cloud job and configure job definition save location
* Create an Azure Blob storage container
* Configure Streaming Units

<details>
  <summary>Answer</summary>

  * Create an IoT Hub and add the Azure Stream Analytics module to the IoT Hub namespace
  * Create an Azure Blob storage container
  * Create an Azure Stream Analytics edge job and configure job definition save location
  * Configure routes
</details>

### Q57

You have data stored in thousands of CSV files in Azure Data Lake Storage Gen2. Each file has a header row followed by a property formatted carriage return (/r) and line feed (/n).

You are implementing a pattern that batch loads the files daily into an Azure SQL data warehouse by using PolyBase.

You need to skip the header row when you import the files into the data warehouse.

Which three actions should you perform in sequence? 

**Actions**
* Create an external data source that uses the abfs location
* Create an external file format and set the First_Row option
* Create an external data source that uses the Hadoop location
* Create a database scoped credential that uses an OAuth2 token and a key
* Use ```CREATE EXERNAL TABLE AS SELECT (CETAS)``` and create a view that removes the empty row

<details>
  <summary>Answer</summary>

  * Create an external file format and set the First_Row option
  * Create an external data source that uses the abfs location
  * Use ```CREATE EXERNAL TABLE AS SELECT (CETAS)``` and create a view that removes the empty row 
</details>

### Q58

You are creating a new notebook in Azure Databricks that will support R as the primary language but will also support Scala and SQL.

Which switch should you use to switch between languages?

A. %<language><br>
B. \\[<language>]<br>
C. \\(<language>)<br>
D. @<Language><br>

<details>
  <summary>Answer</summary>
  A
</details>

### Q59

You use Azure Stream Analytics to receive Twitter data from Azure Event Hubs and to output the data to an Azure Blob storage account.

You need to output the count of tweets during the last five minutes every five minutes. Each tweet must only be counted once.

Which windowing function should you use?

A. a five-minute Session window<br>
B. a five-minute Sliding window<br>
C. a five-minute Tumbling window<br>
D. a five-minute Hopping window that has one-minute hop<br>

<details>
  <summary>Answer</summary>
  C. a five-minute Tumbling window
</details>


### Q60

You are developing a solution that will stream to Azure Stream Analytics. The solution will have both streaming data and reference data.

Which input type should you use for the reference data?

A. Azure Cosmos DB<br>
B. Azure Event Hubs<br>
C. Azure Blob storage<br>
D. Azure IoT Hub<br>

<details>
  <summary>Answer</summary>
  C. Azure Blob storage
</details>

### Q61

You are implementing Azure Stream Analytics functions.

Which windowing function should you use for each requirement? To answer, select the appropriate options in the answer area.

**Segment the data stream into distinct time segments that repeat but do not overlap**<br>
* Hopping
* Session
* Sliding
* Tumbling

**Segment the data stream into distinct time segments that repeat and can overlap**<br>
* Hopping
* Session
* Sliding
* Tumbling

**Segment the data stream to produce an output only when an event occurs**<br>
* Hopping
* Session
* Sliding
* Tumbling

<details>
  <summary>Answer</summary>

  * **Segment the data stream into distinct time segments that repeat but do not overlap**: Tumbling
  * **Segment the data stream into distinct time segments that repeat and can overlap**: Hopping
  * **Segment the data stream to produce an output only when an event occurs**: Sliding
</details>


### Q62

You have an Azure Data Lake Storage Gen2 account that contains JSON files for customers. The files contain two attributes named ```FirstName``` and ```LastName```.

You need to copy the data from the JSON files to an Azure SQL data Warehouse table by using Azure Databricks. A new column must be created that concatenates the ```FirstName``` and ```LastName``` values.

You create the following components:

* A destination table in SQL Data Warehouse
* An Azure Blob storage container
* A service principal

Which five actions should you perform in sequence next in a Databricks notebook?

**Actions** 
* Write the results to Data Lake Storage
* Drop the data frame
* Perform transformations on the data frame
* Mount the Data Lake Storage onto DBFS
* Perform transformations on the file
* Read the file into a data frame
* Specify a temporary folder to stage the data
* Write the results to a table in SQL Data Warehouse

<details>
  <summary>Answer</summary>

  * Read the file into a data frame
  * Perform transformations on the data frame
  * Specify a temporary folder to stage the data
  * Write the results to a table in SQL Data Warehouse
  * Drop the data frame
</details>


### Q63

You have an Azure Storage account and an Azure SQL data warehouse by using Azure Data Factory. The solution must meet the following requirements:

* Ensure that the data remains in the UK South region at all times.
* Minimize administrative effort.

Which type of integration runtime should you use?

A. Azure integration runtime<br>
B. Self-hosted integration runtime<br>
C. Azure-SSIS integration runtime<br>

<details>
  <summary>Answer</summary>
  A
</details>

### Q64

You plan to perform batch processing in Azure Databricks once daily.

Which type of Databricks cluster should you use?

A. job<br>
B. interactive<br>
C. High Concurrency<br>

<details>
  <summary>Answer</summary>
  A
</details>

### Q65

You need to implement an Azure Databricks cluster that automatically connects to Azure Data Lake Storage Gen2 by using Azure Active Directory (Azure AD) integration.

How should you configure the new cluster?

**Cluster Mode**<br>
* High Concurrency
* Premium
* Standard

**Advanced option to enable**<br>
* Azure Data Lake Storage Gen 1 Credential Passthrough
* Table Access Control

<details>
  <summary>Answer</summary>

  * **Cluster Mode**: High Concurrency
  * **Advanced option to enable**: Azure Data Lake Storage Gen 1 Credential Passthrough
</details>


### Q66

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

**Phone-based polling**<br>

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

### Q66.1

You need to ensure that phone-based poling data can be analyzed in the PollingData database.

How should you configure Azure Data Factory?

A. Use a tumbling schedule trigger<br>
B. Use an event-based trigger<br>
C. Use a schedule trigger<br>
D. Use manual execution<br>

<details>
  <summary>Answer</summary>
  C. Use a schedule trigger
</details>


### Q66.2

You need to ensure that Azure Data Factory pipelines can be deployed. How should you configure authentication and authorization for deployments? To answer, select the appropriate options in the answer choices.

**Authorization**<br>
* RBAC
* DAC
* MAC
* Claims

**Authentication**<br>
* Service Principal
* Kerberos
* Certificate-based
* Bearer Token

<details>
  <summary>Answer</summary>

  * **Authorization**: RBAC
  * **Authentication**: Service Principal
</details>

### Q67

A company uses Microsoft Azure SQL Database to store sensitive company data. You encrypt the data and only allow access to specified users from specified locations.

You must monitor data usage, and data copied from the system to prevent data leakage.

You need to configure Azure SQL Database to email a specific user when data leakage occurs.

Which three actions should you perform in sequence?

**Actions**<br>
* In Auditing enable Auditing
* Configure the service to create alerts for threat detections of type Data Exfiltration
* In Firewall and virtual networks, enable Allow access to Azure services
* Enable advanced threat protection
* Configure the service to send email alerts to security@contoso.com

<details>
  <summary>Answer</summary>

  * Enable advanced threat protection
  * Configure the service to send email alerts to security@contoso.com
  * Configure the service to create alerts for threat detections of type Data Exfiltration
</details>

### Q68

You develop data engineering solutions for a company. An application creates a database on Microsoft Azure.
You have the following code:

<img src="/ignacio-alorre/MicrosoftAzure/blob/master/_img/test/test2.png" alt="test2" width="700"/>

Which database and authorization types are used?

**Azure database type**<br>
* Azure Cosmos DB
* Azure SQL Database
* Files
* Blob

**Key Type**<br>
* Resource token
* Master key
* certificate

<details>
  <summary>Answer</summary>

  * **Azure database type**: Azure Cosmos DB
  * **Key Type**: Master Key
</details>

### Q69

You plan to use Microsoft Azure SQL Database instances with strict user access control. A user object must:

* Move with the database if it is run elsewhere
* Be able to create additional users

You need to create the user object with correct permissions.

Which two Transact-SQL commands should you run?

* A. ALTER LOGIN Mary WITH PASSWORD = 'strong_password';
* B. CREATE LOGIN Mary WITH PASSWORD = 'strong_password';
* C. ALTER ROLE db_owner ADD MEMBER Mary;
* D. CREATE USER Mary WITH PASSWORD = 'strong_password';
* E. GRANT ALTER ANY USER TO Mary;

<details>
  <summary>Answer</summary>

  * D. CREATE USER Mary WITH PASSWORD = 'strong_password';  # Moving user if database is run elsewhere
  * C. ALTER ROLE db_owner ADD MEMBER Mary;  # User can create additional users
</details>


### Q70

You manage security for a database that supports a line of business application.

Private and personal data stored in the database must be protected and encrypted.

You need to configure the database to use Transparent Data Encryption (TDE).

Which five actions should you perform in sequence?

**Actions**<br>
* Create a database encryption key using a certificate generated with the master key
* Create a certificate and then create the transfer key using a password
* Set the context to the master database
* Create a master key using a password
* Set the context to the company database
* Enable encryption

<details>
  <summary>Answer</summary>

  * Create a master key using a password
  * Create a certificate and then create the transfer key using a password
  * Set the context to the company database
  * Create a database encryption key using a certificate generated with the master key
  * Enable encryption
</details>

### Q71

You plan to create a new single database instance of Microsoft Azure SQL Database.

The database must only allow communication from the data engineer’s workstation. You must connect directly
to the instance by using Microsoft SQL Server Management Studio.

You need to create and configure the Database. Which three Azure PowerShell cmdlets should you use to
develop the solution?

**Azure PowerShell cmdlets**<br>
* New-AzureRmSqlElasticPool
* New-AzureRmSqlServerFirewallRule
* New-AzureRmSqlServer
* New-AzureRmSqlServerVirtualNetworkRule
* New-AzureRmSqlDatabase

<details>
  <summary>Answer</summary>

  * New-AzureRmSqlServer
  * New-AzureRmSqlServerFirewallRule
  * New-AzureRmSqlDatabase
</details>

### Q72

Your company uses Azure SQL Database and Azure Blob Storage.

All data at rest must be encrypted by using the company’s own key. The solution must minimize administrative
effort and the impact to applications which use the database.

You need to configure security.

What should you implement?

**Azure SQL Database**<br>
* always encrypted
* cell-level encryption
* row-level security
* transparent data encryption

**Azure Storage**<br>
* Azure disk encryption
* secure transport layer security (TLS)
* storage account keys
* default storage service encryption

<details>
  <summary>Answer</summary>

  * **Azure SQL Database**: transparent data encryption
  * **Azure Storage**: storage account keys
</details>


### Q73

You develop data engineering solutions for a company.

A project requires the deployment of data to Azure Data Lake Storage.

You need to implement role-based access control (RBAC) so that project members can manage the Azure
Data Lake Storage resources.

Which three actions should you perform? 

* A. Assign Azure AD security groups to Azure Data Lake Storage.
* B. Configure end-user authentication for the Azure Data Lake Storage account.
* C. Configure service-to-service authentication for the Azure Data Lake Storage account.
* D. Create security groups in Azure Active Directory (Azure AD) and add project members.
* E. Configure access control lists (ACL) for the Azure Data Lake Storage account.

<details>
  <summary>Answer</summary>

  * E. Configure access control lists (ACL) for the Azure Data Lake Storage account.
  * D. Create security groups in Azure Active Directory (Azure AD) and add project members.
  * A. Assign Azure AD security groups to Azure Data Lake Storage.
</details>


**Background**

Proseware, Inc, develops and manages a product named Poll Taker. The product is used for delivering public opinion polling and analysis.

Polling data comes from a variety of sources, including online surveys, house-to-house interviews, and booths at public events.

**Polling data**<br>
Polling data is stored in one of the two locations:
* An on-premises Microsoft SQL Server 2019 database named PollingData
* Azure Data Lake Gen 2

Data in Data Lake is queried by using PolyBase

**Poll metadata**<br>
Each poll has associated metadata with information about the poll including the date and number of respondents. The data is stored as JSON.

**Phone-based polling**<br>
**Security**<br>
* Phone-based poll data must only be uploaded by authorized users from authorized devices
* Contractors must not have access to any polling data other than their own
* Access to polling data must set on a per-active directory user basis

**Data migration and loading**<br>
* All data migration processes must use Azure Data Factory
* All data migrations must run automatically during non-business hours
* Data migrations must be reliable and retry when needed

**Performance**<br>
After six months, raw polling data should be moved to a storage account. The storage must be available in the
event of a regional disaster. The solution must minimize costs.

**Deployments**<br>
* All deployments must be performed by using Azure DevOps. Deployments must use templates used in multiple environments
* No credentials or secrets should be used during deployments

**Reliability**<br>
All services and processes must be resilient to a regional Azure outage.

**Monitoring**<br>

All Azure services must be monitored by using Azure Monitor. On-premises SQL Server performance must be monitored.

You need to ensure polling data security requirements are met.

Which security technologies should you use?

**SQL Server**<br>
* Azure Active Directory user
* Domain Active Directory user
* Managed Identity

**PolyBase**
* Database scoped credential
* Database encryption key
* Application role

<details>
  <summary>Answer</summary>

  * **SQL Server**: Azure Active Directory user
  * **PolyBase**: Database scoped credential
</details>

[TODO] This question is rather large... from 85 to 90

### Q74.1

You develop data engineering solutions for a company.

A project requires the deployment of resources to Microsoft Azure for batch data processing on Azure HDInsight. Batch processing will run daily and must:

* Scale to minimize costs
* Be monitored for cluster performance

You need to recommend a tool that will monitor clusters and provide information to suggest how to scale.

Solution: Monitor cluster load using the Ambari Web UI.

Does the solution meet the goal?
* Yes
* No

<details>
  <summary>Answer</summary>
  No
</details>

Solution: Monitor clusters by using Azure Log Analytics and HDInsight cluster management solutions.

Does the solution meet the goal?

* Yes
* No

<details>
  <summary>Answer</summary>
  Yes
</details>

Solution: Download Azure HDInsight cluster logs by using Azure PowerShell.

Does the solution meet the goal?

* Yes
* No

<details>
  <summary>Answer</summary>
  No
</details>

### Q75

A company is planning to use Microsoft Azure Cosmos DB as the data store for an application. You have the following Azure CLI command:

```
az cosmosdb create -–name "cosmosdbdev1" –-resource-group "rgdev"
```

You need to minimize latency and expose the SQL API. How should you complete the command?

```--default-consistency-level```<br>
* Strong
* Session
* Eventual
* Bounded staleness

```--kind```<br>
* Parse
* MongoDB
* GlobalDocumentDB

<details>
  <summary>Answer</summary>

  * ```--default-consistency-level```: Eventual
  * ```--kind```: GlobalDocumentDB
</details>


### Q76

A company has a Microsoft Azure HDInsight solution that uses different cluster types to process and analyze
data. Operations are continuous.

Reports indicate slowdowns during a specific time window.

You need to determine a monitoring solution to track down the issue in the least amount of time.
What should you use?

* A. Azure Log Analytics log search query
* B. Ambari REST API
* C. Azure Monitor Metrics
* D. HDInsight .NET SDK
* E. Azure Log Analytics alert rule query

<details>
  <summary>Answer</summary>
  * B. Ambari REST API
</details>


### Q77

You manage a solution that uses Azure HDInsight clusters.

You need to implement a solution to monitor cluster performance and status.

Which technology should you use?

* A. Azure HDInsight .NET SDK
* B. Azure HDInsight REST API
* C. Ambari REST API
* D. Azure Log Analytics
* E. Ambari Web UI

<details>
  <summary>Answer</summary>
  E. Ambari Web UI
</details>


### Q78

You configure monitoring for a Microsoft Azure SQL Data Warehouse implementation. The implementation
uses PolyBase to load data from comma-separated value (CSV) files stored in Azure Data Lake Gen 2 using
an external table.

Files with an invalid schema cause errors to occur.

You need to monitor for an invalid schema error.

For which error should you monitor?

* A. EXTERNAL TABLE access failed due to internal error: 'Java exception raised on
call to HdfsBridge_Connect: Error
[com.microsoft.polybase.client.KerberosSecureLogin] occurred while accessing
external file.'

* B. EXTERNAL TABLE access failed due to internal error: 'Java exception raised on
call to HdfsBridge_Connect: Error [No FileSystem for scheme: wasbs] occurred
while accessing external file.'

* C. Cannot execute the query "Remote Query" against OLE DB provider "SQLNCLI11":
for linked server "(null)", Query aborted- the maximum reject threshold (o
rows) was reached while reading from an external source: 1 rows rejected out of
total 1 rows processed.

* D. EXTERNAL TABLE access failed due to internal error: 'Java exception raised on
call to HdfsBridge_Connect: Error [Unable to instantiate LoginClass] occurred
while accessing external file.'

<details>
  <summary>Answer</summary>
  C
</details>

### Q79

A company uses Azure Data Lake Gen 1 Storage to store big data related to consumer behavior.

You need to implement logging.

Solution: Use information stored in Azure Active Directory reports.

Does the solution meet the goal?

* Yes
* No

<details>
  <summary>Answer</summary>
  No
</details>

Solution: Configure Azure Data Lake Storage diagnostics to store logs and metrics in a storage account.

Does the solution meet the goal?

* Yes
* No

<details>
  <summary>Answer</summary>
  Yes
</details>

Solution: Configure an Azure Automation runbook to copy events.

Does the solution meet the goal?

* Yes
* No

<details>
  <summary>Answer</summary>
  No
</details>

### Q80

Your company uses several Azure HDInsight clusters.

The data engineering team reports several errors with some applications using these clusters.

You need to recommend a solution to review the health of the clusters.

What should you include in your recommendation?

* A. Azure Automation
* B. Log Analytics
* C. Application Insights

<details>
  <summary>Answer</summary>
  * B. Log Analytics
</details>

### Q81

Your company uses Microsoft Azure SQL Database configured with Elastic pools. You use Elastic Database
jobs to run queries across all databases in the pool.

You need to analyze, troubleshoot, and report on components responsible for running Elastic Database jobs.

You need to determine the component responsible for running job service tasks.

Which components should you use for each Elastic pool job services task? 

**Components**<br>
* Control Database
* Azure Service Bus
* Azure Storage
* Job Service

**Task**<br>
* Execution results and diagnostics: __________
* Job launcher and tracker: __________
* Job metadata and state: ___________

<details>
  <summary>Answer</summary>

  * Execution results and diagnostics: Azure Storage
  * Job launcher and tracker: Job Service
  * Job metadata and state: Control Database
</details>

### Q82

Contoso, Ltd. plans to configure existing applications to use Azure SQL Database.

When security-related operations occur, the security team must be informed.

You need to configure Azure Monitor while minimizing administrative effort.

Which three actions should you perform?

* A. Create a new action group to email alerts@contoso.com.
* B. Use alerts@contoso.com as an alert email address.
* C. Use all security operations as a condition.
* D. Use all Azure SQL Database servers as a resource.
* E. Query audit log entries as a condition.

<details>
  <summary>Answer</summary>

  * C. Use all security operations as a condition.
  * B. Use alerts@contoso.com as an alert email address.
  * A. Create a new action group to email alerts@contoso.com.
</details>


### Q83

You have a container named Sales in an Azure Cosmos DB database. Sales has 120 GB of data. Each entry in
Sales has the following structure.

```json
{
  OrderId: number,
  OrderDetailId: number,
  ProudctName: string,
  # Other information that might vary
}
```

The partition key is set to the ```OrderId``` attribute.

Users report that when they perform queries that retrieve data by ```ProductName```, the queries take longer than
expected to complete.

You need to reduce the amount of time it takes to execute the problematic queries.

Solution: You create a lookup collection that uses ```ProductName``` as a partition key.

Does this meet the goal?

* Yes
* No

<details>
  <summary>Answer</summary>
  No
</details>

Solution: You create a lookup collection that uses ```ProductName``` as a partition key and ```OrderId``` as a value.

Does this meet the goal?

* Yes
* No

<details>
  <summary>Answer</summary>
  Yes
</details>

Solution: You change the partition key to include ```ProductName```.

Does this meet the goal?
* Yes
* No

<details>
  <summary>Answer</summary>
  B
</details>

### Q84

You have a new Azure Data Factory environment.

You need to periodically analyze pipeline executions from the last 60 days to identify trends in execution
durations. The solution must use Azure Log Analytics to query the data and create charts.

Which diagnostic settings should you configure in Data Factory?

**Log Type**<br>
* ActivityRuns
* AllMetrics
* PipelineRuns
* TriggerRuns

**Storage location**<br>
* An Azure event hub
* An Azure Storage account
* Azure Cosmost DB
* Azure Log Analytics

<details>
  <summary>Answer</summary>

  * **Log Type**: PipelineRuns
  * **Storage location**: An Azure Storage account
</details>

### Q85

You are implementing automatic tuning mode for Azure SQL databases.

Automatic tuning is configured as shown in the following table.

<img src="/ignacio-alorre/MicrosoftAzure/blob/master/_img/test/test1.png" alt="test1" width="700"/>

For each of the following statements, select Yes if the statement is true.

* Force Plan for the database is ON: __________
* Create Index for the database is ON: ____________
* Drop Index for the database is ON: ____________

<details>
  <summary>Answer</summary>

  * Force Plan for the database is ON: Yes
  * Create Index for the database is ON: Yes
  * Drop Index for the database is ON: No
</details>

### Q86

You need to receive an alert when Azure SQL Data Warehouse consumes the maximum allotted resources.

Which resource type and signal should you use to create the alert in Azure Monitor?

**Resource Type**<br>
* Resource group
* SQL server
* SQL data warehouse
* Subscription

**Signal**<br>
* CPU used
* Data IO percentage
* DWU limit
* DWU used

<details>
  <summary>Answer</summary>

  * **Resource Type**: SQL data warehouse
  * **Signal**: DWU limit
</details>

### Q86

You have an Azure SQL database that has masked columns.

You need to identify when a user attempts to infer data from the masked columns.

What should you use?

* A. Azure Advanced Threat Protection (ATP)
* B. custom masking rules
* C. Transparent Data Encryption (TDE)
* D. auditing

<details>
  <summary>Answer</summary>
  * D. auditing
</details>

### Q87

**Background**<br>
Proseware, Inc, develops and manages a product named Poll Taker. The product is used for delivering public
opinion polling and analysis.

Polling data comes from a variety of sources, including online surveys, house-to-house interviews, and booths
at public events.

**Polling data**<br>
Polling data is stored in one of the two locations:

* An on-premises Microsoft SQL Server 2019 database named PollingData
* Azure Data Lake Gen 2

Data in Data Lake is queried by using PolyBase

**Poll metadata**<br>
Each poll has associated metadata with information about the poll including the date and number of
respondents. The data is stored as JSON.

**Phone-based polling**<br>
**Security**
* Phone-based poll data must only be uploaded by authorized users from authorized devices
* Contractors must not have access to any polling data other than their own
* Access to polling data must set on a per-active directory user basis

**Data migration and loading**<br>
* All data migration processes must use Azure Data Factory
* All data migrations must run automatically during non-business hours
* Data migrations must be reliable and retry when needed

**Performance**<br>
After six months, raw polling data should be moved to a storage account. The storage must be available in the
event of a regional disaster. The solution must minimize costs.

**Deployments**<br>
* All deployments must be performed by using Azure DevOps. Deployments must use templates used in multiple environments
* No credentials or secrets should be used during deployments

**Reliability**<br>
All services and processes must be resilient to a regional Azure outage.

**Monitoring**<br>
All Azure services must be monitored by using Azure Monitor. On-premises SQL Server performance must be monitored.

You need to ensure phone-based polling data upload reliability requirements are met. How should you configure monitoring?

**Metric**<br>
* FileCount
* BlobCapacity
* FileCapacity

**Aggregation**<br>
* Avg
* Sum

<details>
  <summary>Answer</summary>

  * **Metric**: FileCapacity
  * **Aggregation**: Avg
</details>

### Q88

A company has a real-time data analysis solution that is hosted on Microsoft Azure. The solution uses Azure
Event Hub to ingest data and an Azure Stream Analytics cloud job to analyze the data. The cloud job is
configured to use 120 Streaming Units (SU).

You need to optimize performance for the Azure Stream Analytics job.

Which two actions should you perform? 

* A. Implement event ordering
* B. Scale the SU count for the job up
* C. Implement Azure Stream Analytics user-defined functions (UDF)
* D. Scale the SU count for the job down
* E. Implement query parallelization by partitioning the data output
* F. Implement query parallelization by partitioning the data input

<details>
  <summary>Answer</summary>

  * B. Scale the SU count for the job up
  * F. Implement query parallelization by partitioning the data input
</details>

### Q89

You manage a process that performs analysis of daily web traffic logs on an HDInsight cluster. Each of the 250
web servers generates approximately 10 megabytes (MB) of log data each day. All log data is stored in a single
folder in Microsoft Azure Data Lake Storage Gen 2.

You need to improve the performance of the process.

Which two changes should you make? 

* A. Combine the daily log files for all servers into one file
* B. Increase the value of the ```mapreduce.map.memory``` parameter
* C. Move the log files into folders so that each day’s logs are in their own folder
* D. Increase the number of worker nodes
* E. Increase the value of the ```hive.tez.container.size``` parameter

<details>
  <summary>Answer</summary>

  * A. Combine the daily log files for all servers into one file
  * C. Move the log files into folders so that each day’s logs are in their own folder
</details>

### Q90

A company builds an application to allow developers to share and compare code. The conversations, code
snippets, and links shared by people in the application are stored in a Microsoft Azure SQL Database instance.
The application allows for searches of historical conversations and code snippets.

When users share code snippets, the code snippet is compared against previously share code snippets by
using a combination of Transact-SQL functions including ```SUBSTRING```, ```FIRST_VALUE```, and ```SQRT```. If a match
is found, a link to the match is added to the conversation.

Customers report the following issues:

* Delays occur during live conversations
* A delay occurs before matching links appear after code snippets are added to conversations

You need to resolve the performance issues.

Which technologies should you use?

Technologies:

* **Delays in conversations**: __________________
* **Delays in match links**: ____________________

<details>
  <summary>Answer</summary>

  * **Delays in conversations**: memory optimised table
  * **Delays in match links**: materialized view
</details>

### Q91

You manage a Microsoft Azure SQL Data Warehouse Gen 2.

Users report slow performance when they run commonly used queries. Users do not report performance
changes for infrequently used queries.

You need to monitor resource utilization to determine the source of the performance issues.

Which metric should you monitor?

* A. Cache used percentage
* B. Local tempdb percentage
* C. DWU percentage
* D. CPU percentage
* E. Data IO percentage

<details>
  <summary>Answer</summary>
  A
</details>