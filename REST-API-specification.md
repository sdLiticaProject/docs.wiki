# Overview
This page contains an overview of sdLitica platform REST API specification

# REST API structure

```
sdlitica
    `--/api ----------------------------------------[GET]
         `--/v1 ------------------------------------[GET]
              |--/profile
                   |--/login -----------------------[POST]
                   |--/logout ----------------------[POST]
                   |--/me --------------------------[GET]
              |--/timeseries -----------------------[GET,POST]
                      `--/[ts-id] ------------------[GET,POST,DELETE]
              |--/timeseriesstreams ----------------[GET,POST]
                      `--/[tss-id]
```