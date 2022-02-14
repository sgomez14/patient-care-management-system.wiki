Devices will send measurements data packets in a JSON format. It must adhere to the following schema.

As you see below, the measurements keys allows for device to send multiple readings of the same type in one package. Furthermore, if a device is capable of taking different measurement types at the same time, then it can also send the various readings together. 

# Fields/Keys
* patientID: int
* deviceID: int
* deviceType: int
* measurements: keys paired with lists that continue dictionaries
  * measurementKey (eg temperature, blood_pressure, oximeter, pulse, etc)
      * list contain dictionaries with measurement data
         * measurementKey: int 
         * unit: int or string (tbd)
         * timestamp: string accordin to ISO 8601
         * comments: string


# Sample JSON File

![sample_measurement_json](https://user-images.githubusercontent.com/30096097/153942483-1319f557-6fcc-4005-8b72-47d20e05471f.png)

