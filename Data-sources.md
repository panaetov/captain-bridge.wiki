Data sources are those from where you take your data to form metrics, dashboards and plannings in Captain Bridge.
Data taken from them forms a new data base, Mongo. Any changes in data source are collected periodically by function named "Indexing, while any operations over this data base don't affect original data source.

# Indexing. 
Indexing is a process made by Captain Bridge. During indexing Captain Bridge fetches data of issues and sprints from your instance of Jira, then normalizes it and saves to Mongo database, so you can query data in metrics.

Indexing will happen periodically after configuration of connection to Jira is finished or you can start indexing any time using buttons in interface.


# [Example of adding data source](https://github.com/panaetov/captain-bridge/wiki/Jira)

 
 