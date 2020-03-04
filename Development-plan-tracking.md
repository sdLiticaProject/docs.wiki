Let's keep current progress and plan on this wiki page to easily track where we are

Legend:
 * ToVerify - most probably it is implemented, we need to check that this item really works
 * ToImplement - currently missing piece we need to implement

# User Management Story

* Registration of new user via REST API
  * **[ToVerify]**: We have an API endpoint that can be used to register new user with defined username and password
  * **[ToVerify]**: When user provide existing name for registration, REST API will return status 409 Conflict
* Identifying user in the system via REST API
  * **[ToVerify]**: User can login to the system with username and password 
  * **[ToVerify]**: User will get system access token for correct username and password
  * **[ToVerify]**: User will get 401 response from REST API for non-valid username and password

# User is able to manage time-series data in the system

* Uploading new time-series entity
  * **[ToImplement]**: With valid access token, user can pass CSV file along with minimal metadata to the system.
    * **[ToImplement]**: Data from CSV file will be persisted in Influx database
    * **[ToImplement]**: Passed metadata will be passed to the MySQL management storage

* Uploading new time-series entity
  * **[ToImplement]**: With valid access token, user can get list of uploaded time-series entities
  * **[ToImplement]**: With valid access token, user can get details of its time series by time-series id
    * **[ToImplement]**: User can access actual data for selected time-series with pagination from Influx database
    * **[ToImplement]**: User can retrieve selected time-series metadata from MySQL storage