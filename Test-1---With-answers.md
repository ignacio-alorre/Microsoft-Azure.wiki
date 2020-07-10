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
