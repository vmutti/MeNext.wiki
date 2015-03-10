# General:
* All Data requests go through handler.php
* For testing purposes, you may use [this](https://menext.me/) which stays fairly up to date with the newest Github updates.
* To maintain the session, have cookies enabled
* In general, these functions will return a JSON associative array with an key called 'status' that will either have a value of 'success' or 'failed'
* If the status is 'failed', there may also be an array with the key of 'errors' that contains a list (probably only with one value) of error messages describing what went wrong.

# GET Requests
* [[getCurrentVideo]]
* [[listJoinedParties]]
* [[listUnjoinedParties]]
* [[listVideos]]
* [[loginStatus]]
* [[logOut]]

# POST Requests
* [[addVideo]]
* [[createParty]]
* [[fbLogin]]
* [[joinParty]]
* [[login]]
* [[markVideoWatched]]
* [[register]]
* [[removeVideo]]
* [[vote]]