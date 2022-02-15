Devices will send measurements data packets in a JSON format. It must adhere to the following schema.

As you see below, the measurements keys allows for device to send multiple readings of the same type in one package. Furthermore, if a device is capable of taking different measurement types at the same time, then it can also send the various readings together. 

For a device to successfully send data, the keys within the JSON file must match the keus 

# Fields/Keys

The primary keys are the following:
1. patientID: int
2. deviceID: int
3. deviceType: int
4. measurements: keys paired with lists that continue dictionaries

If any primary keys are missing or if there are duplicate keys, then sending device measurements will fail.

***
The `measurement` key will have a dictionary with keys being the type of measurement and the values will be a list of dictionaries containing the measurement data packet.

Measurement type keys can include:

1. temperature
2. blood_pressure
3. oximeter
4. pulse
5. weight
6. glucometer

Any other keys provided will be rejected.


***

The first key in the inner data dictionary must match the key of its parent type. Failure to match will cause the packet to fail.

The inner data dictionary must have four keys, and they are as follows:

* measurementKey: must match parent key (e.g. temperature, blood_pressure, oximeter, etc)
* unit: int or string (tbd)
* timestamp: string according to ISO 8601
* comments: string


# Sample JSON File

![sample_measurement_json](https://user-images.githubusercontent.com/30096097/153942483-1319f557-6fcc-4005-8b72-47d20e05471f.png)

