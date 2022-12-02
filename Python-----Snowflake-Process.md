## Ways of integrating Python and Snowflake

### Read table from Snowflake into Pandas:
* Reading a table of Snowflake
1. pd.read_sql(query, connection)


* Writing to a table from Pandas
1. write_pandas() -> This Function can be used to write our pandas df into snowflake table that we specify.
