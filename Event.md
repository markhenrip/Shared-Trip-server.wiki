The endpoint goup responsible for most event-related operations, excluding those performed by the admin. 
All routes must be prefixed by `<our server address>/api/v1/`.

# POST .../event
Creates an event.

Request body:

    {
        "user": <admin id> (int)
        "location": <destination address> (string <=50)
        "name": <name of the trip> (string <=50)
        "description": <e.g means of transportation> (string <=200)
        "total_cost": <travel/accomodation costs> (int)
        "spots": <total number of free spots> (int)
        "start_date": <yyyy-MM-dd> (string)
        "end_date": <yyyy-MM-dd> (string)
        "private": <0 if no, 1 if yes> (int)
    }

Response body:

    {
        "event_id": <id of newly created event> (int)
    }