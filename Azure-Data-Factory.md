## Components

### Datasets:

Dataset is a named view of data that simply points or references the data you want to use in your activities as inputs and outputs.

Datasets identify data within different data stores, such as tables, files, folders, and documents. For example, an Azure Blob dataset specifies the blob container and folder in Blob storage from which the activity should read the data.

The dataset represents the structure of the data within the linked data stores, and the linked service defines the connection to the data source. For example, an Azure Storage linked service links a storage account to the data factory. An Azure Blob dataset represents the blob container and the folder within that Azure Storage account that contains the input blobs to be processed.

Source: https://docs.microsoft.com/en-us/azure/data-factory/concepts-datasets-linked-services


Datasets need to be created in a different tab (below pipelines).

There in "Connection" you select the Linked service along with the Linked Service Properties.

In case you need to parameterize any field, you can prepare the variables from the tab "Parameters" by giving them a name and a type.
You can refer those variables from "Connection" by writting @dataset().variablename

The parameters defined for the Dataset will be later available in Dataset properties, once linked into another activity.

You can optionally provide schema information to the Dataset 


### Linked Services

Before you create a dataset, you must create a linked service to link your data store to the data factory. Linked services are much like connection strings, which define the connection information needed for Data Factory to connect to external resources.

Linked services can be created in the ADF via the management hub

**Data store linked services**
You can find the list of data stores supported by Data Factory from [connector overview](https://docs.microsoft.com/en-us/azure/data-factory/copy-activity-overview#supported-data-stores-and-formats)

**Compute linked services**
You can find the list of compute environments supported by Data Factory from [supported enviroment overview](https://docs.microsoft.com/en-us/azure/data-factory/compute-linked-services)


### Integration Runtime 

It is the compute infraestructure used by Azure Data Factory to provide the following data integration capabilities across different networks environments

* Data Flow
* Data Movement
* Activity Dispatch
* SSIS package execution

In Data Factory, an activity defines the action to be performed. A linked service defines a target data store or a compute service. An integration runtime provides the bridge between the activity and linked Service. It's referenced by the linked service or activity, and provides the compute environment where the activity either runs on or gets dispatched from.

Integration Runtime can be created in the ADF via the management hub

### Azure integration runtime

An Azure integration runtime can:

* Run Data Flows in Azure
* Run copy activity between cloud data stores
* Dispatch the following transform activities in public network: Databricks Notebook/ Jar/ Python activity, HDInsight Hive activity, HDInsight Pig activity, HDInsight MapReduce activity, HDInsight Spark activity, HDInsight Streaming activity, Azure Machine Learning Studio (classic) Batch Execution activity, Azure Machine Learning Studio (classic) Update Resource activities, Stored Procedure activity, Data Lake Analytics U-SQL activity, .NET custom activity, Web activity, Lookup activity, and Get Metadata activity.