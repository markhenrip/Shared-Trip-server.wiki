The endpoint goup responsible for most user-related and some user-initiated operations. 
All routes must be prefixed by `<our server address>/api/v1/`.

# POST .../user
Creates the user. Currently only based on facebook information. if user already exists, then updates their information according to body. 

Request body:

    {
        "fb_id": <facebook id>(string <=50)
        "name": <user's name>(string <=50)
        "gender": <the user's gender>(string <=10)
        [optional] "picture:" <user's profile picture URI>(string)
    }

Response body:

    {
        "id": <user id>(int)
        "description": <user's description>(string <=100, null by default)
    }

# GET user/{userId}
Returns information about the user with the given id.

Response body:

    {
        "id": <user id>(int)
        "name": <user's name>(string)
        "gender": <user's gender>(string)
        "birthdate": <user's birthday, null by default>(string)
        "user_desc": <user's description>(string <=100, null by default)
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

