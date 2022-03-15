This page outlines the various functions available within the Device API

# 1. Device sends patient measurements
> `send_measurements(json_file: str, passing_a_file=False)`

Input: 
1. json file name as a string (eg temperature.json), or json string
2. boolean indicating whether the json file argument is an actual file name or a json string. default is set to false

Returns: `List[bool, str]` where index 0 is the success of API call and index 1 is a string message about the success/failure of API call.

Device must send data in JSON format according to format outlined in [Device Measurement Data Packet](https://github.com/sgomez14/patient-care-management-system/wiki/Branching-Strategy).


# 2. Device validate JSON file
> `validate_JSON(json_file: str, passing_a_file=False)`

Input:
1. json file name as a string (eg temperature.json), or json string
2. boolean indicating whether the json file argument is an actual file name or a json string. default is set to false

Returns: `List[bool, str]` where index 0 is the success of API call and index 1 is a string message about the success/failure of API call.

Developers can validate their JSONs with this API call.

# URL Endpoints for REST API

* host domain = http://patient-care-system-api.us-east-1.elasticbeanstalk.com/

*  [host domain]/device/send-measurements/[json string]
    * must make POST request with json string added at the end of URL


* [host domain]/device/validate/[json string]
    * must make GET request with json string added at the end of URL