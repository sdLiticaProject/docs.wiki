# Overview

This page contains overall architecture of sdLitica Time-series analysis platform.

# General overview
![Solution High-level overview](https://github.com/sdLiticaProject/docs/raw/master/schemas/export/sdLitica-HighLevelOverview.png)

## Components definition
### REST API handlers
**REST API Management Front-end** - Handlers and services which provide ability to perform management operations like user registration, profile management, authorization (obtaining token) and so on.

**REST API Analytics Front-end** - Handlers and services which provide ability to manage analytic works for current user. This API will allow to see the history of competed requests with respected results and track progress of ongoing works. API provides an ability to start computation of selected kinds of analytical computations for the uploaded data.

**REST API Data-Push Front-end** - Handlers and services allowing end-user to upload (in various formats like CSV or JSON) or stream time-series data to the system.

### Core services
**Platform Core** - Key management services used to process management data in the system, like users information, metadata of uploaded user-data (time-series), metadata for analytics results and so on

**Analytiics Management Core** - Set of platfrom services for processing analytics requests and retrieving analytics results for the logged in user

**Data-Push Core** - Services for transfromation data from user formats to common system format of the time-series structures to be stored in centralized time-series storage

### Key storage components
**SQL database** - is used for general management infromation and metadata about uploaded users data (time-series) and nalytics requests processings

**NoSQL Storage** - is used to store free-from results of analytics execution. Since different kinds of execution may result in different kinds of results - free-form NoSQL storage provides more flexibility to persist them

**TimeSeries Database** - is very efficient storage for time-series data. In this storage such kind of data can be stored in a very efficient way (from space consumption perspective) and can be well searched and retrieved quickly.

### Data Processing Network (DPN)
**Data Processing Network (DPN)** - is a distributed system focused on distributed processing of analytics requests on end-user data. This is a Jenkins-like group of executors which are managed and synchronized via efficient messages-based RabbitMQ cluster.

## Solution Code based on Components Definition

