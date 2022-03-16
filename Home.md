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



