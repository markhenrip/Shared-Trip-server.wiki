Welcome to the Shared-Trip-server wiki!

Will use this wiki as API doc. Links and table of contents are being constantly updated.

# Event
POST [Create an event](https://github.com/markhenrip/Shared-Trip-server/wiki/Event#post-event)

POST [Join an event](https://github.com/markhenrip/Shared-Trip-server/wiki/Event#post-eventeventidjoin)

GET [Retrieve basic information about an event](https://github.com/markhenrip/Shared-Trip-server/wiki/Event#get-eventeventid)

GET [Search for an event by its name and/or location](https://github.com/markhenrip/Shared-Trip-server/wiki/Event#get-eventsearchnamenamepartlocationlocationpart)

PUT [Update event information (without image)](https://github.com/markhenrip/Shared-Trip-server/wiki/Event#put-eventeventid)

PUT [Update event image](https://github.com/markhenrip/Shared-Trip-server/wiki/Event#put-eventeventidupload)

DELETE [Delete an event](https://github.com/markhenrip/Shared-Trip-server/wiki/Event#delete-eventeventid)

# User

POST [Create a user](https://github.com/markhenrip/Shared-Trip-server/wiki/User#post-user)

GET [Basic information about a user](https://github.com/markhenrip/Shared-Trip-server/wiki/User#get-useruserid)

GET [Basic information based on user's Facebook id](https://github.com/markhenrip/Shared-Trip-server/wiki/User#get-userfbuseridfacebookid)

GET [Full user information based on Facebook or Google id if user exists](https://github.com/markhenrip/Shared-Trip-server/wiki/User#get-userexistsfb_idgoogle_id)

GET [Events that the user can see while browsing](https://github.com/markhenrip/Shared-Trip-server/wiki/User#get-useruseridbrowse)

GET [Approval/ownership status for the user about an event](https://github.com/markhenrip/Shared-Trip-server/wiki/User#get-useruserideventeventidstatus)

GET [The events which the user has requested to join or successfullyjoined](https://github.com/markhenrip/Shared-Trip-server/wiki/User#get-useruseridjoined)

PUT [Update the user's profile description or birthday](https://github.com/markhenrip/Shared-Trip-server/wiki/User#put-useruserid)

DELETE [Leave an event](https://github.com/markhenrip/Shared-Trip-server/wiki/User#delete-useruserideventeventid)

# Admin

GET [Events where current user is admin](https://github.com/markhenrip/Shared-Trip-server/wiki/Admin#get-adminuseridevents)

GET [Pending join requests for an event](https://github.com/markhenrip/Shared-Trip-server/wiki/Admin#get-adminuserideventeventidpending)

PUT [Approve user](https://github.com/markhenrip/Shared-Trip-server/wiki/Admin#put-adminapprove)

PUT [Decline and ban user](https://github.com/markhenrip/Shared-Trip-server/wiki/Admin#put-adminban)