The endpoint goup responsible for most user-related and some user-initiated operations. 

All routes must be prefixed by `<our server address>/api/v1/`.

The responses are all JSON.

# POST .../user
Creates the user based on Facebook or Google information. If user already exists, then updates their information according to body. Returns all the available information. 

Request body:

    {
        [optional if google_id is set] "fb_id": <Facebook id>(string <=50)
        [optional if fb_id is set] "google_id": <Google id>(string <=50)
        "name": <user's name>(string <=50)
        [optional] "gender": <the user's gender>(string <=10)
        [optional] "picture:" <user's profile picture URI>(string)
    }

Response body:

    {
        "id": <user id>(int)
        "name": <user's name>(string)
        "gender": <user's gender>(string)
        "birthdate": <user's birthday, null by default>(string)
        "user_desc": <user's description>(string, null by default)
        "user_pic": <user's profile picture URI>(string)
        "fb_id": <user's Facebook id>(string)
        "google_id":<user's Google id>(string)
    }

# GET user/{userId}
Returns information about the user with the given id.

Response body:

    {
        "id": <user id>(int)
        "name": <user's name>(string)
        "gender": <user's gender>(string)
        "birthdate": <user's birthday, null by default>(string)
        "user_desc": <user's description>(string, null by default)
        "user_pic": <user's profile picture URI>(string)
    }

# GET user/fb?userId={facebookId}
Returns user information based on their facebook id. 

Response body:

    {
        "id": <user id>(int)
        "name": <user's name>(string)
        "gender": <user's gender>(string)
        "birthdate": <user's birthday, null by default>(string)
        "user_desc": <user's description>(string <=100, null by default)
        "user_pic": <user's profile picture URI>(string)
    }

# GET user/exists?{fb_id=}&{google_id=}
Returns all available user data if they exist. Otherwise response body is empty. 

Response body:

    {
        "id": <user id>(int)
        "name": <user's name>(string)
        "gender": <user's gender>(string)
        "birthdate": <user's birthday, null by default>(string)
        "user_desc": <user's description>(string, null by default)
        "user_pic": <user's profile picture URI>(string)
        "fb_id": <user's Facebook id>(string)
        "google_id":<user's Google id>(string)
    }

# GET user/{userId}/browse
Returns the events that user sees in their Browse Events view. `approved`, `banned` and `pending` are mutually exclusive. 

Response body: 

    {
        [array of Events]
    }

Event:
 
    {
        "admin_id": <admin id> (int)
        "location": <destination address> (string)
        "name": <name of the trip> (string)
        "description": <e.g means of transportation> (string)
        "total_cost": <travel/accomodation costs> (int)
        "spots": <total number of free spots> (int)
        "start_date": <yyyy-MM-dd> (string)
        "end_date": <yyyy-MM-dd> (string)
        "private": <0 if no, 1 if yes> (int)
        "file": <base64 encoded image or plain URI> (string)
        "approved": <1 if yes, 0 otherwise>(int)
        "pending": <1 if yes, 0 otherwise>(int)
        "banned": <1 if yes, 0 otherwise>(int)
    }

# GET user/{userId}/event/{eventId}/status
Returns an event's approval/ownership status for the user specified. 

Response body:

    {
        "is_admin": <1 if user is event's admin, 0 otherwise>(int)
        "approved": <1 if yes, 0 otherwise>(int)
        "banned": <1 if yes, 0 otherwise>(int)
    }

# GET user/{userId}/joined
Returns the events which the user has requested to join. 

Response body: 

    {
        [array of Events]
    }

Event:
 
    {
        "user": <admin id> (int)
        "location": <destination address> (string)
        "name": <name of the trip> (string)
        "description": <e.g means of transportation> (string)
        "total_cost": <travel/accomodation costs> (int)
        "spots": <total number of free spots> (int)
        "start_date": <yyyy-MM-dd> (string)
        "end_date": <yyyy-MM-dd> (string)
        "private": <0 if no, 1 if yes> (int)
        "file": <base64 encoded image or plain URI> (string)
    }

# PUT user/{userId}
Updates the specified user's description and/or birthday. Either or both must be present. Returns nothing. 

Request body:

    {
        [optional] "description": <the user profile description>(string <=100)
        [optional] "birthday:" <yyyy-MM-dd>(string)
    }

# DELETE user/{userId}/event/{eventId}
Takes down the user's join request or approved participation from an event. If the user is banned, returns an error message. 

Response body (debugging only):

    {
        "is_admin":<1 if the user was the admin, 0 otherwise>(int)
    {

Error response body (status code 200 for now):

    {
        "error":"banned"
    {