Applications syncing their chat logs with the Chat Module will send data packets in a JSON format. It must adhere to the Chat Module JSON schema.

The schema is available at in the Chat Module's [data directory.](https://github.com/sgomez14/patient-care-management-system/blob/main/src/chat/data/message_packet_schema.json)

# Sample JSON File

![sample_chat_json](https://user-images.githubusercontent.com/30096097/158360861-529b564d-807b-4ee1-8411-de2e8b6c1add.png)


As you can see from the sample JSON, an application can transmit multiple message packets at once. 

For an application to successfully send chat data, the keys within the JSON file must match the keys outlined below.

# Fields/Keys

The primary keys are the following:
1. `api_access_token`: int
2. `message_packet`: list of dictionaries containing message packets

If any primary keys are missing or if there are duplicate keys, then chat packet transmission will fail.

***
The `message_packet` key will have a list of dictionaries containing a specific key/value format.

The message_packet key will include:

1. `message_id`: int
2. `session_id`: int
3. `timestamp`: timestamp ISO 8601
4. `device`: string
5. `sender`: dictionary containing an User object
6. `recipients`: list of dictionaries containing User object
7. `attachments`: dictionary containing lists for variable media types

Any other keys provided within the message packet will be rejected.


### Defining User Object

The User object is a dictionary containing one main key: `user`.

The `user` key is paired with a dictionary containing the following keys:

1. `username`: string
2. `user_id`: int
3. `first_name`: string
4. `last_name`: string

### Defining Attachments

Currently, the `attachment` key has a dictionary with the following keys:

1. `media`: list of URLs for retrieving photos and video
2. `voice`: list of URLs for retrieving voice/audio files
3. `files`: list of URLs for retrieving any other file type





