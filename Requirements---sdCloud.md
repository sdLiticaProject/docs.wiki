# Overview
**sdCloud** project (http://sdcloud.io) is a cloud based environment designed and build to work with System Dynamics (SD) models. One of the activities available in the system is execution of SD models. As a result of execution user gets big amount of data represented by a number of time-series. Each series describes history of states of each stock in the model over execution time. Depending on model scale, size of modelling step and length of model execution, amount of generated data may significantly vary, but in most cases, it will be large enough, to make it hard to process it manually.

From **sdCloud** project perspective, it is require to have a secure link to the **sdLitica** platfrom to perfrom following:
1. Transfer model execution results as a time series wrapped into a JSON representation to the sdLitica
2. Scedule pre-defined set of analutic operations to be perfromed
3. Monitor progress of analytics computation
4. Retrieve generated analytic results

By default on a first phase, it is required to provide following:
1. Interpolation of each time-series
2. Approximation of each passed time-series
3. Etrapolation of each passed time-series

# Use-cases

## Basic model results analysis

As a user of sdCloud platform I'm working with my models there. When I'm executing a model - as a result I'm getting a model execution results which are represented by a time-series table that contains set of mandatory and model-specific columns. Mandatory columns are Time and Time delta. Model specific columns depend on model definition.

To get more rich experience with sdCloud I want to be able to pass model execution results to the sdLitica platfrom to get interpolation and approximation equations for selected columns from model execution results and see them back in sdCloud ui in model execution results section.
