This page outlines the various functions available within the Chat API

# 1. Validate Message Packet
> `validate_message_packet(chat_packet: str)`

Input: 
1. JSON string containing chat messages.

Returns: `List[bool, str, int, dictionary]`.

Index Values:
- Index 0 is a boolean for the success of API call
- Index 1 is a string message about the success/failure of API call.
- Index 2 is a HTTP response status code
- Index 3 is a dictionary containing validated JSON string

Application must send data in JSON format according to format outlined in [Chat Module Data Structure](https://github.com/sgomez14/patient-care-management-system/wiki/Chat-Module-Data-Structure).


# 2. Store/Sync Chat Message
> `store_chat_message(chat_packet: str)`

Input:
1. JSON string containing chat messages.

Returns: `List[bool, str, int]`.

Index Values:
- Index 0 is a boolean for the success of API call
- Index 1 is a string message about the success/failure of API call.
- Index 2 is a HTTP response status code

Application must send data in JSON format according to format outlined in [Chat Module Data Structure](https://github.com/sgomez14/patient-care-management-system/wiki/Chat-Module-Data-Structure).

# 3. Query for Single Chat Message by Message_ID
User can get a single chat message.


Static method for `ChatDB` class.


> `find_by_message_id(message_id: int)`

Input: 
1. Integer for message ID.

Returns: `List[bool, str, int, data]`.

Index Values:
- Index 0 is a boolean for the success of API call
- Index 1 is a string message about the success/failure of API call.
- Index 2 is a HTTP response status code
- Index 3 is the message data

# 4. Query for All Messages Associated with a Session_ID
User can retrieve all of the messages in a given chat session.


Static method for `ChatDB` class.

> `find_by_session_id(session_id: int)`

Input: 
1. Integer for session ID.

Returns: `List[bool, str, int, data]`.

Index Values:
- Index 0 is a boolean for the success of API call
- Index 1 is a string message about the success/failure of API call.
- Index 2 is a HTTP response status code
- Index 3 is the message data

# 5. Query for All Messages Associated with a Message Owner
User can find all the messages submitted by a particular application.


Static method for `ChatDB` class

> `find_by_message_owner(message_owner: int)`

Input: 
1. Integer for message owner.

Returns: `List[bool, str, int, data]`.

Index Values:
- Index 0 is a boolean for the success of API call
- Index 1 is a string message about the success/failure of API call.
- Index 2 is a HTTP response status code
- Index 3 is the message data


# URL Endpoints for REST API

#### Applications making API requests to the Chat module must have valid API access token. Access tokens are granted by the application administrator.

* host domain = http://patient-care-system-api.us-east-1.elasticbeanstalk.com/


***


*  [host domain]`/chat/validate-chat-packet/<string:chat_json>`
    * must make GET request with JSON string added at the end of URL
    * chat_json is JSON string outlined in [Chat Module Data Structure](https://github.com/sgomez14/patient-care-management-system/wiki/Chat-Module-Data-Structure).


***


*  [host domain]`/chat/get-chat-by-message-id/<string:token_and_id_json>`
    * must make GET request with JSON string added at the end of URL
    * variable passed is a JSON string: {"api_access_token": int, "message_id": int}

***


*  [host domain]`/chat/get-chat-by-session-id/<string:token_and_id_json>`
    * must make GET request with JSON string added at the end of URL
    * variable passed is a JSON string: {"api_access_token": int, "session_id": int}

***

*  [host domain]`/chat/get-chat-by-message-owner/<string:token_and_id_json>`
    * must make GET request with JSON string added at the end of URL
    * variable passed is a JSON string: {"api_access_token": int, "message_owner": int}


***


*  [host domain]`/chat/store-chat/<string:chat_packet>`
    * must make GET request with JSON string added at the end of URL
    * chat_packet is JSON string outlined in [Chat Module Data Structure](https://github.com/sgomez14/patient-care-management-system/wiki/Chat-Module-Data-Structure).
