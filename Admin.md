The endpoint goup responsible for actions performed by an event admin. 

All routes must be prefixed by `<our server address>/api/v1/`

The responses are all JSON.

# GET .../admin/{userId}/events
Returns all the events which the given user is the admin of. 

Respone body: 

    {
        "event_id": <id of newly created event> (int)
        "admin_id": <id of event admin> (int)
        "location": <destination address> (string)
        "name": <name of the trip> (string)
        "description": <e.g means of transportation> (string)
        "total_cost": <travel/accomodation costs> (int)
        "spots": <total number of free spots> (int)
        "start_date": <yyyy-MM-dd hh:mm:ss> (string)
        "end_date": <yyyy-MM-dd hh:mm:ss> (string)
        "private": <0 if no, 1 if yes> (int)
        "event_picture": <base64 encoded image or image uri> (string)
        "users_pending": <the amount of unanswered join requests at the moment>(int)
    }

# GET admin/{userId}/event/{eventId}/pending
Returns information about the users that have pending join requests for this event. 

Response body: 

    {
        [array of Users]
    }

User:
    {
        "id": <user id>(int)
        "name": <user's name>(string)
        "gender": <user's gender>(string)
        "birthdate": <user's birthday, null by default>(string)
        "user_desc": <user's description>(string, null by default)
        "user_pic": <user's profile picture URI>(string)
    }

# PUT admin/{userId}/approve
Approves the user joining an event. Returns nothing. If join request does not exist, does nothing. 

Request body:

    {
        "event": <event id>(int)
        "user": <user id>(int)
    }

# PUT admin/{userId}/ban
declines the user joining an event and bans them from the event. Returns nothing. If join request does not exist, does nothing. 

Request body:

    {
        "event": <event id>(int)
        "user": <user id>(int)
    }