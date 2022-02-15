This page outlines the various functions available within the Device API

***

1. Device sends patient measurements
> `send_measurements(json_file: str)`

Input: json file name as a string

Returns: `List[bool, str]` where index 0 is the success of API call and index 1 is a string message about the success/failure of API call.

Device must send data in JSON format according to format outlined in [Device Measurement Data Packet](https://github.com/sgomez14/patient-care-management-system/wiki/Branching-Strategy).

***

2. Device validate JSON file
> `validate_JSON(json_file: str)`

Input: json file name as a string

Returns: `List[bool, str]` where index 0 is the success of API call and index 1 is a string message about the success/failure of API call.

Developers can validate their JSONs with this API call.
