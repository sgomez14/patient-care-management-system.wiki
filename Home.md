# Welcome to the patient-care-management-system wiki!

![patient-care-tech-stock-photo](https://user-images.githubusercontent.com/30096097/158366479-efe90e53-8889-4120-8311-d840c5192667.jpg)

# Progress Report

This page describes my progress in developing the several modules for the Patient Care Management System.

## Design Strategy for Device and Chat Modules

The driving principle for these two modules is processing data in a scalable fashion. In particular, the Device module allows for a device to send N number of measurement readings for each type of measurement supported. Furthermore, a device can send multiple measurement types in one packet. In Figure 1, you can see a data packet for a device that provides both temperature and blood pressure readings. Within the temperature section there are two sets of measurements. This format permits to send many different measurements with just one packet. This cuts down on the total number of API calls a user has to make in order to register their data with the Device module.

Figure 1: Device Data Packet with Temperature and Blood Pressure Data


![image](https://user-images.githubusercontent.com/30096097/158489978-f2c43e19-57e0-41ac-8df2-3acf126b0d10.png)


Similarly with the Chat module, a messaging application can register as many messages they want with just one data packet. Figure 2 showcases a chat packet that has two chat messages.

Figure 2: Chat Packet Showing Two Messages

![image](https://user-images.githubusercontent.com/30096097/158490668-8246fbd0-2226-43e6-b21e-1b2ad19b6b62.png)

## Functionality of Device and Chat Modules

The Device module's main user stories include a device sending measurements, a developer want to validate their JSON data packet, registering a device wit the module, checking to see if the device is registered, and lastly removing a device from the registered list. The device registration operations enable basic authentication for devices sending information to the module. This provide a moderate level of safety and integrity to the data transmitted to the Device module.

This concept of authentication also carried into the Chat module. All applications making an API call to the module must provide their api-access_token. Currently, the system does not provision access-tokens to applications. But, the code is setup to check for those token. Future development of this module will include a method for interfacing applications to request an access token. 

The Chat module assists developers by providing an API call that validates chat packets. Furthermore, this module enables applications to submit their chat logs and then query for data along several levels. As outlined in the [Chat Interface API documentation](https://github.com/sgomez14/patient-care-management-system/wiki/Chat-Interface-API), a user can query for a single chat message using a `message_id`. Next, an application using a `session_id` can query for all messages that occurred in a given session. Lastly, the `message_owner` id returns all messages that were stored by a given application.

## Device and Chat API in Action

An important lesson in this project was learning how to setup a Flask application using AWS Elastic Beanstalk. The base URL is [http://patient-care-system-api.us-east-1.elasticbeanstalk.com/](http://patient-care-system-api.us-east-1.elasticbeanstalk.com/)



Figure 3 shows a Chat API call to get a message by providing an access token and a message_id. 

![image](https://user-images.githubusercontent.com/30096097/158496563-b0ba2ba6-bc08-4089-bf96-9120322fc973.png)

The next several screenshots show the sequence of performing device registration operations.

Figure 4 shows a Device API call to check if `device_id = 1234` is registered.

![image](https://user-images.githubusercontent.com/30096097/158497042-575f4b20-aea0-409d-b0c8-aa05e1f26708.png)

Figure 5 shows a Device API call to register `device_id = 1234`.

![image](https://user-images.githubusercontent.com/30096097/158497181-809acf8c-f5e6-4635-934e-1df6d2ac9615.png)

Figure 6 displays the error message for trying to register a device that is already registered.

![image](https://user-images.githubusercontent.com/30096097/158497284-b528dc0d-2d7c-4a1b-9f9c-674874bb5120.png)

Figure 7 now provides the result of removing a device.

![image](https://user-images.githubusercontent.com/30096097/158497424-37cb10a0-14b8-4ee4-ab5f-6e2b39086337.png)


## Lessons Learned from Device and Chat Module Development

I gained an appreciation for designing how to communicate that a function call within my system worked. My design includes returning a list where the first index is a boolean, index two is a message describing what happened, index three is HTTP response code. Sometimes, a fourth element is included to provide data to the calling function. I chose this design because it made it simple to query whether a function call worked. More importantly, the message provides actionable information if an error occurs. Lastly, the HTTP response codes aid in differentiating whether a call failed because of a conflict in the data or because the data requested simply does not exist in the system.


A second valuable lesson was logging events throughout the application, especially errors. These logged errors were viable in debugging the AWS API deployment. When I put the Chat module on AWS, I was perplexed as to why my local MongoDB calls worked fine within my local development environment, but did not within AWS. The AWS logs repeatedly showed a ServerTimeOut exception. This reminded me that I needed to add my AWS deployment IP address to MongoDB's IP access list. Logs can shine some light to the dark pit of inexplicable software bugs. They are even more important in distributed deployment like AWS where the go-to `print(error message)` to terminal is not possible and/or practical. 


## Further Development for Device and Chat Modules

The Device modules simulates a database for measurements and device IDs with local Python lists. However, I implement a connection to a cloud MongoDB database in the Chat module. I wish to implement a MongoDB database for the Device module as well.

The Chat module API calls for requesting stored messages work marvelously. They are able to verify a access tokens and querying the database. However, there is some bug with the validate and store message calls that prevents them executing properly. Small JSON strings pass easily in the API call, but big JSON chat packets cause the transmission to fail. This issue requires further investigation. 






