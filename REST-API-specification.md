- [Overview](#overview)
- [REST API structure](#rest-api-structure)
- [Endpoints specification](#endpoints-specification)
  * [General: /api](#general---api)
  * [General: /api/vX](#general---api-vx)
  * [Profiles: /api/v1/profile](#profiles---api-v1-profile)
  * [Profiles: /api/v1/profile/login](#profiles---api-v1-profile-login)
  * [Profiles: /api/v1/profile/logout](#profiles---api-v1-profile-logout)
  * [Profiles: /api/v1/profile/me](#profiles---api-v1-profile-me)
  * [Profiles: /api/v1/profile/register](#profiles---api-v1-profile-register)
  * [Profiles: /api/v1/profile/activate](#profiles---api-v1-profile-activate)
  * [Time-series: GET -> /api/v1/timeseries](#time-series--get-----api-v1-timeseries)
  * [Time-series: POST -> /api/v1/timeseries](#time-series--post-----api-v1-timeseries)
  * [Time-series: GET -> /api/v1/timeseries/{ts-id}](#time-series--get-----api-v1-timeseries--ts-id-)
  * [Time-series: POST -> /api/v1/timeseries/{ts-id}](#time-series--post-----api-v1-timeseries--ts-id-)
  * [Time-series: DELETE -> /api/v1/timeseries/{ts-id}](#time-series--delete-----api-v1-timeseries--ts-id-)
- [API objects](#api-objects)
  * [EntityPage](#entitypage)
  * [EntityListPage](#entitylistpage)

# Overview
This page contains an overview of sdLitica platform REST API specification

# REST API structure

```
sdlitica
    `--/api ------------------------------------------------[GET]
         `--/v1 --------------------------------------------[GET]
              |--/profile
                   |--/login -------------------------------[POST]
                   |--/logout ------------------------------[POST]
                   |--/me ----------------------------------[GET]
                   |--/register-----------------------------[POST]
                   |--/activate-----------------------------[POST]
              |--/timeseries -------------------------------[GET,POST]
                      `--/[ts-id] --------------------------[GET,POST,DELETE]
                            |--/data -----------------------[GET,POST]
                            `--/analytics ------------------[GET]
              |--/timeseriesstreams ------------------------[GET,POST]
                      `--/[tss-id]
                            |--/data -----------------------[GET,POST]
                            |--/streamAnalytics ------------[GET]
                                 |--/configuration ---------[GET]
                                 `--/results ---------------[GET]
                            `--/analytics ------------------[GET]
```
# Endpoints specification

## General: /api
| Property       | Value |
| -------------- | ----- |
| Auth required? | No    |
| HTTP method    | GET   |
### Description
Returns a list of available API version

## General: /api/vX
| Property       | Value |
| -------------- | ----- |
| Auth required? | No    |
| HTTP method    | GET   |
### Description
Returns a list of endpoints available it version X

## Profiles: /api/v1/profile
| Property       | Value |
| -------------- | ----- |
| Auth required? | No    |
| HTTP method    | GET   |
### Description
Blank placeholder for profiles API group. This API always returns 204 No Content unless we decide to return anything meaningful :)

## Profiles: /api/v1/profile/login
| Property       | Value |
| -------------- | ----- |
| Auth required? | No    |
| HTTP method    | POST  |
### Description
Authenticate a user using login and password pair and get a token to interact with the rest of API's which require authentication

Requets payload:

    {
        "Name": "<userName>",
        "Password": "<password>"
    }

Response codes:
* 200 - User was successfully authenticated and response payload will contain access token
* 401 - Pair Name/Password present in the request doesn't match any profile known to the system

## Profiles: /api/v1/profile/logout
| Property       | Value |
| -------------- | ----- |
| Auth required? | Yes   |
| HTTP method    | POST  |
### Description
This method is used to log user out. Practically it means that token, used to authenticate this request will be terminated and removed from the system and it will not be posible to use it in the future.

Response codes:
* 204 - In case of successful logging out, server will not return any payload
* 401 - If request was signed with invalid or expired token request will not be authenticated

## Profiles: /api/v1/profile/me
| Property       | Value |
| -------------- | ----- |
| Auth required? | Yes   |
| HTTP method    | GET   |
### Description
Retrieve infomation about user profile. User is identified by a token passed in request header

Response codes:
* 200 - User was successfuly authenticated and its profile will be returned in response payload
* 401 - If request was signed with invalid or expired token request will not be authenticated

## Profiles: /api/v1/profile/register
| Property       | Value |
| -------------- | ----- |
| Auth required? | No    |
| HTTP method    | POST  |
### Description
This method is used for creation of new user account in the system.

Request payload:

    {
        "UserName": "<userName>",             /* required, unique */
        "Password": "<password>",             /* required */
        "Email": "<someUser@example.com>",    /* required, unique, format-checked*/
        "DisplayName": "John Doe",            /* optional */
        "Organization": "My cool org",        /* optional */
        "Position": "Researcher"              /* optional */
    }

Response codes:
* 200 - New user account was successfully created
* 400 - Bad request if some fileds provided by user are invalid

## Profiles: /api/v1/profile/activate
| Property       | Value |
| -------------- | ----- |
| Auth required? | No    |
| HTTP method    | POST  |
### Description
When profile is create it is not activated (in production environemnt) by default. After profile creation email is sent to specified email address with activation code. This API is used to pass token to server to activate profile. It is not possible to login to the profile which is not activated yet.

Request payload:

    {
        "ActivationToken": "<tokenToActivateAccount>"
    }

Response codes:
* 200 - New user account was successfully activated
* 400 - Bad request if activation token is not recognized by server
* 419 - Expired (from [Laravel Framework](https://github.com/laravel/framework)), token recognized by server, but it is expired

## Time-series: GET -> /api/v1/timeseries
| Property       | Value |
| -------------- | ----- |
| Auth required? | Yes   |
| HTTP method    | GET   |
### Description
Get a list of time-serieses available for the current user identified by his access token. List of time series entities contains their meta-data and supports regular pagination.

Response codes:
* 200 - List of time-series was successfully retried from server
* 401 - If request was signed with invalid or expired token request will not be authenticated

## Time-series: POST -> /api/v1/timeseries
| Property       | Value |
| -------------- | ----- |
| Auth required? | Yes   |
| HTTP method    | POST  |
### Description
Create a new time-series object for current user.

Request payload:

    {
        "Name": "Name of the time-series object",         /* required, length:255 */
        "Description": "Description of the time series",  /* required, length: 2000 */
        "Tags": [ "tag1", "tag2" ]                        /* list of tags assigned to time series*/
    }

Response codes:
* 200 - Time-series was successfully created. Response payload will contain object with assigned id
* 400 - There were issues with passed data, i.e. required fileds missing or length constraints violated
* 401 - If request was signed with invalid or expired token request will not be authenticated

## Time-series: GET -> /api/v1/timeseries/{ts-id}
| Property       | Value |
| -------------- | ----- |
| Auth required? | Yes   |
| HTTP method    | GET   |
### Description
Get details of a time-series entry by its unique id

Response codes:
* 200 - If time series exists and reacheable for current user - response will contains its details
* 404 - If time series doesn't exixts or it is not accessbiel by current user
* 401 - If request was signed with invalid or expired token request will not be authenticated

## Time-series: POST -> /api/v1/timeseries/{ts-id}
| Property       | Value |
| -------------- | ----- |
| Auth required? | Yes   |
| HTTP method    | POST  |
### Description
Replace metadata for timeseries identified by ts-id.

Request payload:

    {
        "Name": "Name of the time-series object",         /* required, length:255 */
        "Description": "Description of the time series",  /* required, length: 2000 */
        "Tags": [ "tag1", "tag2" ]                        /* list of tags assigned to time series*/
    }

Response codes:
* 200 - Time-series was successfully updated. Response payload will contain updated time-series entry
* 400 - There were issues with passed data, i.e. required fileds missing or length constraints violated
* 404 - If time series doesn't exixts or it is not accessbiel by current user
* 401 - If request was signed with invalid or expired token request will not be authenticated


## Time-series: DELETE -> /api/v1/timeseries/{ts-id}
| Property       | Value  |
| -------------- | ------ |
| Auth required? | Yes    |
| HTTP method    | DELETE |
### Description
Delete metadata for timeseries identified by ts-id with all its assigned/uploaded data.

Response codes:
* 204 - Time-series was successfully deleted. No response expected from server
* 404 - If time series doesn't exixts or it is not accessbiel by current user
* 401 - If request was signed with invalid or expired token request will not be authenticated
***

# API objects


sdLitica REST API operates with two main kinds of object:
  - EntityPage - When API is returning only on one object (one model, one execution status and so on)
  - EntityListPage - When API is returning number of object (i.e. list of models)

## EntityPage

Generic structure of the EntityPage response type is shown on the example below.

```
{
   "Entity": {
      "propName1": 13,
      "propName2": "value 2",
      /* Other properties of returned entity */
   },
   "Links": [
      {
         "Type": "Self",
         "Href": "http://someServer/sdLitica/api/v1/someEntities/entityId"
      },
      {
         "Type": "Canonical",
         "Href": "http://someServer/sdLitica/api/v1/someEntities/entityId"
      }
   ]
}
```

This page always contains two parts:
  - Entity - containing actually data for the requested object
  - Links - Links to this page (Actually link at which given response was provided)

## EntityListPage

Generic structure of the EntityListPage response type is shown on the example below.

```
{
"Entities": [
      {
      "propName1": 13,
      "propName2": "value 2",
      /* Other properties of returned entity */
         "Links": [
            {
               "Type": "Self",
               "Href": "http://someServer/sdLitica/api/v1/someEntities/entityId1"
            },
            {
               "Type": "Canonical",
               "Href": "http://someServer/sdLitica/api/v1/someEntities/entityId1"
            }
         ]
      },
      {
      "propName1": 16,
      "propName2": "value 2",
      /* Other properties of returned entity */
         "Links": [
            {
               "Type": "Self",
               "Href": "http://someServer/sdLitica/api/v1/someEntities/entityId2"
            },
            {
               "Type": "Canonical",
               "Href": "http://someServer/sdLitica/api/v1/someEntities/entityId2"
            }
         ]
      }
   ],
   "Links": [
      {
         "Type": "Self",
         "Href": "http://someServer/sdLitica/api/v1/someEntities"
      },
      {
         "Type": "Canonical",
         "Href": "http://someServer/sdLitica/api/v1/someEntities"
      }
   ]
}
```