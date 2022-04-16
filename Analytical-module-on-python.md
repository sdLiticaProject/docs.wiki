# Analytical module on python
This page covers running an analytical module featured in this pull request: https://github.com/sdLiticaProject/code/pull/78

## How to run
In order to start analytical module, you must have a python interpreter with libraries listed in requirements.txt (https://github.com/sdLiticaProject/code/blob/psuprun/practice_python/modules/python/requirements.txt).
Configuration is done by editing data classes in configs/config.py (https://github.com/sdLiticaProject/code/blob/psuprun/practice_python/modules/python/configs/config.py) or changing their properties in the script after initializing them. 
Example: 
`influx_config = InfluxConfig()`
`influx_config.port=8086`

To start an analytical module, execute start_service.py with python interpreter: 

`python start_service.py`

## How to write new functions
Easiest way to define new analytical function is to write one with signature `def method(influx_client, message_body)` and then declare it in the dictionary with methods from the module. For example: `approximation_methods = { '*.approximation_linear': LinearApproximation }`

This dictionary then is imported in start_service.py, where these methods are binded to their routing keys. 

