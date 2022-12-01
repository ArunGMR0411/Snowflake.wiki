Welcome to Arun GMR's Snowflake wiki!

###  Use case of Snowflake over Regular Relational DBs and Warehouses:
* Snowflake is used in Projects where OLAP is given priority over OLTP.
* Relational DBs are On-Prem while Snowflake is in Cloud.
* In our case, Data is being migrated to Snowflake, the main reasons being: 
> 1. We have multiple Data Science Projects on top of the Data Warehouse which was built on Oracle. Thus, its a better idea to use OLAP systems instead of OLTP Systems.
> 2. And we don't have huge load of data loaded into Datawarehouse on Daily basis - Thus Snowflake will be able to handle that as well.
* On top of this, Snowflake is built on top Cloud Infrastructures like AWS, Azure and GCP. Multiple significance comes out of this:
> 1. Fail Over
> 2. Scalability.
> 3. Cost Effective - Billed based on usage.


Credits:
[Oracle_vs_SF](https://www.analytics.today/blog/oracle-vs-snowflake)

