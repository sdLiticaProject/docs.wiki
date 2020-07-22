# Overview

Goal of this page is to collect infromation on how we can accept data (time serieses) by sdLitica platfrom for future processing and analysis

# Static data upload

This is the simplest way to push time series data into our platfrom. Static means that end-user uploads a data snapshot into our system in one of supported fromats. We can support following:
 - CSV file with headers
   - uploaded as Multi-part request
   - uploaded as a request payload
 - JSON time-series 
   - Slim JSON-timeseries (array of two arrays) - [StackOverflow](https://stackoverflow.com/a/30243605)
     - uploaded as Multi-part request
     - uploaded as a request payload
   - JTS JSON-timeseries - [JTS from eagle.io](https://docs.eagle.io/en/latest/reference/historic/jts.html#:~:text=JSON%20Time%20Series-,JSON%20Time%20Series,exported%20via%20the%20HTTP%20API.)
     - uploaded as Multi-part request
     - uploaded as a request payload

# Incoming data streaming

Next important way of data retrieval is supporting an incoming data stream. In this scenario, user will create a time-series and set its type to incoming-stream. After that we will create a unique URL that will be albe to accept incoming data stream via sequence of POST requests or one single long staying POST request

# Data Snooping

In this case, our platform will poll a remote accessible data source with configured cadence. When user will create new time series he will set its type to snooping. For this kind of time seriece, following configurations will be required:
  - Remote URL to be polled
  - Credentials (if needed) //TBD credentials types to support
  - Data transformation function. Following options will be supported:
    - Remote XML to JTS (First we will transfrom XML -> JSON and then apply json2json)
    - Remote JSON to JTS (via json2json)

To do json2json transfromation we will use [JOLT](https://github.com/bazaarvoice/jolt), [JSLT](https://github.com/schibsted/jslt) or something else