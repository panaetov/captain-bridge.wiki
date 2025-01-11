# What is Captain Bridge?

Captain Bridge is a tool for building metrics about performance of your team using data of Jira, Git and many other sources. 
Additional function is planning backlog for each employee based on personal employee performance and task sizes. 
To make all this possible Captain Bridge does next:

* collects data of sources into its database with purpose-built periodic jobs,
* provides a query costructor over collected data,
* provides charts presenting results of saved queries,
* provides planning tool predicting when issues will be finished.

# Architecture

![](https://storage.yandexcloud.net/captain-bridge/architecture3.png)

### Server
Backend of the service.

### Index Periodic Job
Periodic job that collects and normalizes data from data sources. Normalized data goes to mongo database.

### Planning Periodic Job
Periodic job that is used for planning feature.


# Installation

## docker-compose


```
version: '3'
services:
  mongo:
    image: mongo:7.0-jammy
    environment:
      - MONGO_INITDB_ROOT_USERNAME=dbuser
      - MONGO_INITDB_ROOT_PASSWORD=dbpassword
    ports:
      - '27017:27017'
    volumes:
      - ./data:/data/db

  migrations:
    image: cryptolynx/captain-bridge:latest
    command: migrate
    depends_on:
      - mongo

    environment:
      - SERVICE_DB_DSN=mongodb://dbuser:dbpassword@mongo:27017
      - SERVICE_DB_NAME=db1
      - SERVICE_DB_CAFILE=
      - SERVICE_DB_CAFILE_URL=
      - SERVICE_BASIC_URL="http://server:8000"
      - SERVICE_LOG_LEVEL=INFO

    stdin_open: true
    tty: true

  server:
    image: cryptolynx/captain-bridge:latest
    command: server
    depends_on:
      - migrations

    ports:
      - "8000:8000"

    environment:
      - SERVICE_SERVER_PORT=8000
      - SERVICE_DB_DSN=mongodb://dbuser:dbpassword@mongo:27017
      - SERVICE_DB_NAME=db1
      - SERVICE_DB_CAFILE=
      - SERVICE_DB_CAFILE_URL=
      - SERVICE_BASIC_URL="http://server:8000"
      - SERVICE_LOG_LEVEL=INFO

    stdin_open: true
    tty: true

  index-jira-job:
    image: cryptolynx/captain-bridge:latest
    command: index_jira
    depends_on:
      - migrations

    environment:
      - SERVICE_DB_DSN=mongodb://dbuser:dbpassword@mongo:27017
      - SERVICE_DB_NAME=db1
      - SERVICE_DB_CAFILE=
      - SERVICE_DB_CAFILE_URL=
      - SERVICE_BASIC_URL="http://server:8000"
      - SERVICE_LOG_LEVEL=INFO

    stdin_open: true
    tty: true

  planning-job:
    image: cryptolynx/captain-bridge:latest
    command: actualize_plannings
    depends_on:
      - migrations

    environment:
      - SERVICE_DB_DSN=mongodb://dbuser:dbpassword@mongo:27017
      - SERVICE_DB_NAME=db1
      - SERVICE_DB_CAFILE=
      - SERVICE_DB_CAFILE_URL=
      - SERVICE_BASIC_URL="http://server:8000"
      - SERVICE_LOG_LEVEL=INFO

    stdin_open: true
    tty: true
```
Then open http://localhost:8000 in your favourite browser.