The endpoint goup responsible for most event-related operations, excluding those performed by the admin. 

All routes must be prefixed by `<our server address>/api/v1/`.

The responses are all JSON.


# POST .../event
Creates an event. If picture file is missing, one of default pictures will be chosen. 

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
        "file": <picture file> (binary)
    }

Response body:

    {
        "event_id": <id of newly created event> (int)
    }

# POST .../event/{eventId}/join
Creates an event join request that then needs to be either approved or rejected (banned) by admin. Returns nothing. If the same request already exists, creates nothing.

Request body:

    {
        "user": <participator id> (int)
    }

# GET .../event/{eventId}
Returns information about the event with given id.
NB! The string value of `event_picture` might be very long, depending on file size and format.

Response body:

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
    }

# GET .../event/search?name={namePart}&location={locationPart}
Searches for events that have {namePart} in their name and/or {locationPart} in their destination address. Case-insensitive. 

Must specify either one or both parameters. In case both are present, only results that meet both criteria are shown. 

Response body:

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
    }

# PUT .../event/{eventId}
Changes the data of an existing event based on request body. Returns nothing. 

NB! Does not update the image

Request body (at least one parameter must be present):

    {
        [optional] "admin": <admin id> (int)
        [optional] "location": <destination address> (string <=50)
        [optional] "name": <name of the trip> (string <=50)
        [optional] "description": <e.g means of transportation> (string <=200)
        [optional] "total_cost": <travel/accomodation costs> (int)
        [optional] "spots": <total number of free spots> (int)
        [optional] "start_date": <yyyy-MM-dd> (string)
        [optional] "end_date": <yyyy-MM-dd> (string)
        [optional] "private": <0 if no, 1 if yes> (int)
    }


# PUT .../event/{eventId}/upload
Updates the image attached to event. The event body must only contain the file, name does not matter. Returns nothing.


# DELETE .../event/{eventId}
Deletes the event with given id. Returns nothing. 

Note: might move under Admin later