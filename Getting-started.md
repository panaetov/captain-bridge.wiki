# What is Captain Bridge?

Captain Bridge is a tool for building metrics about performance of your team using data of Jira, Git and many other sources. To make it possible Captain Bridge

* collects data of sources into its database with purpose-built periodic jobs,
* provides a query costructor over collected data,
* provides charts presenting results of saved queries.

# Architecture

![](https://storage.yandexcloud.net/captain-bridge/architecture_2.png)

### Web Front
Web frontend of the service.

### Server
Backend of the service.

### Index Periodic Job
Periodic job that collects and normalizes data from data sources. Normalized data goes to mongo database.

### Planning Periodic Job
Periodic job that is used for planning feature.


# Installation

## docker-compose

