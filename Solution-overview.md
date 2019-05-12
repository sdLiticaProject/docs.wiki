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

## Solution Architecture based on Components Definition
The following image reflects layers, components and projects of the solution code. Moreover, the dependecy of the layers are illustrated by the arrows. 
In the code, the solution itselfs corresponds a `.sln` file, the layers correspond to folders and, components and projects correspond to `.csproj`.

![Solution Architecture](https://github.com/sdLiticaProject/docs/raw/master/schemas/export/sdLitica-SolutionArchitecture.png)


### Layers
The layers of the architecture were created with the aim of decouple each component and separate them based on responsabilities:

**Apps** - This layer should receives only projects that are runnable, i.e., where the Target Framework is `netcoreapp2.2` or similar, and the project corresponds to a REST interface or other project that can be published. These project should reference each corresponding `bootstrap` project. For instance, `sdLitica.Management.WebAPI` will only reference `sdLitica.Management.Bootstrap` project. 

**Infrastruture** - This layer should receives cross-cutting projects, i.e., those projects that aggregate common solution classes, used by many others projects, such as `Utils`, `Exceptions`, `Logs`, `Helpers` and others. 
Here an exception exists and it is the `bootstrap` project: this project should *never* be referenced by any other project than corresponding project from `Apps` layer. And, the `bootstrap` project should reference every project that must be bootstraped by itself (e.g. services, repositories, etc). Mainly, the `bootstrap` project configures services for dependency injection.

**Services** - This layer contains main core projects. These projects should comprise any classes that run business procedure or any amount of code that uses Entities, Repositories, general data or heavy processing. Further, the `controller` classes from `Apps` layer (inside REST projects) should reference directly a `service` class, or through an `interface`. Do not put great amount of code into `controllers`, put into `services`.

**Domain** - This layer contains projects with definitions from Entities, interfaces from repositories (data contracts) and any other classes that represent a `Model` class. These projects should *not* reference any other project than `infrastructure` projects. Also, the domain classes should be cohesive.

**Data** - This layer should contains projects that access data sources directly, i.e., SQL database, NoSQL documents, TimeSeries database. Please, note that only these projects should reference external libraries such as MySQL or MongoDB or InfluxDB libraries. Normally, a class into data project should implement an interface from the domain layers, with its data manipulation behavior/contract (methods).