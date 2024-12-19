# What is Captain Bridge?

Captain Bridge is a tool for building metrics about performance of your team using data of Jira, Git and many other sources. To make it possible Captain Bridge

* collects data of sources into its database with periodic jobs,
* provides a query constructor,
* provides charts presenting results of queries.

# Architecture

![](https://storage.yandexcloud.net/captain-bridge/architecture.png)

### Captain Bridge Front
Web frontend of the service.

### Captain Bridge Front
Backend of the service.

### Index Periodic Job
Periodic job that collects and normalizes data from data sources. Normalized data goes to mongo database.

### Planning Periodic Job
Periodic job that is used for planning feature.