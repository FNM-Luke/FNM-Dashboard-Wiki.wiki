# Queries
`Required Permission: Admin`

The queries page is a development only page for directly querying the SQL database.

![image](https://user-images.githubusercontent.com/120603044/207730361-b11e1456-8363-41b5-a341-db447651af55.png)

## Query Input
The text field at the top of the page allows you to type an SQL query.
The following keywords are disabled and will result in an exception if included in the SQL query:
- INSERT
- UPDATE
- ALTER
- DELETE
- DROP
- SET
- CREATE

This is to prevent any tampering of data, as this tool is intended for read only access for admins.

Once you have entered your query, click Execute to run the query. The results will show in the the table below.

## Results Table
After a query successfully executes and returns some rows the results table will populate with the results of the query.
You can sort the table by column, or export the data to a CSV.

## Query Link
After executing a query, the query link will update with the link to this query. You can use this to load the query on another admin's computer.

# Utilities
The utilities tab provides a unix timestamp converter, to covert between a human readable date & time to a unix timestamp (milliseconds since the unix epoch, 01/01/1970)

![image](https://user-images.githubusercontent.com/120603044/207730697-775348d8-fab9-414f-b844-d093406ed630.png)
