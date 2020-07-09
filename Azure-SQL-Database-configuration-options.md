### Configuration Options

**<u>DTUs</u>**<br>
DTUs stands for Database Transaction Unit and is a combined measure of compute, storage and IO resources. Think of the DTU model as a simple, preconfigured purchase option.

**<u>vCores</u>**<br>
vCores gives you greater control over what compute and storage resources you are creating and paying for. vCore model enables you to configure resources independently.

**<u>SQL elastic pools</u>**<br>
SQL elastic pools relate to eDTUs. They enable you to buy a set of compute and storage resources that are shared among all the databases in the pool. Each database can use the resources they need

**<u>SQL Managed Instances</u>**<br>
The SQL managed instance creates a database with near 100% compatibility with the latest SQL Server on-premises Enterprise Edition database engine, useful for SQL Server customers who would like to migrate on-premises servers instance in a "lift and shift" manner

### Automatic tuning on server

* As of March 2020, new Azure defaults for automatic tuning are as follows:

  * ```FORCE_LAST_GOOD_PLAN``` = ```enabled```
  * ```CREATE_INDEX``` = ```disabled```
  * ```DROP_INDEX``` = ```disabled```

* Existing servers with no automatic tuning preferences configured are automatically configured to INHERIT the Azure defaults. This applies to all customers currently having server settings for automatic tuning in an undefined state.

* The general recommendation is to manage the automatic tuning configuration at server level so the same configuration settings can be applied on every database automatically. Configure automatic tuning on an individual database only if you need that database to have different settings than others inheriting settings from the same server.

[Source](https://docs.microsoft.com/en-us/azure/azure-sql/database/automatic-tuning-enable?view=sql-server-2017)




