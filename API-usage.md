# General:
* All Data requests go through handler.php
* For testing purposes, you may use [this](http://vmutti.com/) which stays fairly up to date with the newest Github updates.
* To maintain the session, either have cookies enabled or send the session id(see login) as either a POST or GET variable called `token`
* In general, these functions will return a JSON associative array with an key called 'status' that will either have a value of 'success' or 'failed'
* If the status is 'failed', there may also be an array with the key of 'errors' that contains a list (probably only with one value) of error messages describing what went wrong.

# GET Requests:
## listVideos:
### Takes:
* action:
  * listVideos
* partyId:
  * The partyId of the party you are currently in.
* token(see General)

#### Example:
```json
{"action":"listVideos","partyId":"1"}
 ```

### Returns:
* An array of associative arrays describing videos queued to play with the following key-value pairs as the value associated with the 'videos' key in the main array:
  * youtubeId:
    * The Youtube ID of a video (for "https://www.youtube.com/watch?v=Du0XUOEIQ7Y" this would be "Du0XUOEIQ7Y").
  * title:
    * The title for a video.
  * submissionId:
    * The unique id for a video in the MeNext database.
  * username:
    * The username of the user that submitted the video to MeNext
  * rating:
    * The total vote standing of the video
  * userRating:
    * The vote that the current user made on the video



* Example:

```json
{"status":"success","videos":[{"youtubeId":"qRuNxHqwazs","title":"Powerthirst","submissionId":"1","username":"admin","rating":null,"userRating":null},
{"youtubeId":"DfFUjGwvfrU","title":"Say Anything - Hebrews W\/ Lyrics","submissionId":"2","username":"admin","rating":null,"userRating":null},
{"youtubeId":"W45DRy7M1no","title":"Boom Goes the Dynamite","submissionId":"3","username":"admin","rating":null,"userRating":null}]}
```

## getCurrentVideo:
### Takes:
* action:
  * getCurrentVideo
* partyId:
  * The partyId of the party you are currently in.
* token(see General)

#### Example:
```json
{"action":"getCurrentVideo","partyId":"1"}
 ```

### Returns:
* An associative array with the following key-value pairs as the value associated with the 'video' key in the main array:
  * youtubeId:
    * The Youtube ID of a video (for "https://www.youtube.com/watch?v=Du0XUOEIQ7Y" this would be "Du0XUOEIQ7Y").
  * title:
    * The title for a video.
  * submissionId:
    * The unique id for a video in the MeNext database.
  * username:
    * The username of the user that submitted the video to MeNext
  * rating:
    * The total vote standing of the video
  * userRating:
    * The vote that the current user made on the video

* Example:

```json
{"status":"success","video":{"youtubeId":"qRuNxHqwazs","title":"Powerthirst","submissionId":"1","username":"admin","rating":null,"userRating":null}}
```

# POST Requests:
## register:
### Takes:
* action:
  * "register"
* username:
  * username of the account to create
* password:
  * password of the account to create

#### Example:
```json
{"action":"register","username":"josh", "password":"sw@g4dAyz"}
 ```

### Returns:
* Creates an account with the data provided
* A JSON encoded associative array with the following key-value pairs:
  * token:
    * The Session ID of the session maintaining the user data if the operation was successful.
* Example:
```json
{"status":"success","token":"asdf1234"}
```

## login:
### Takes:
* action:
  * "login"
* username:
  * username of the account to log into
* password:
  * password of the account to log into

#### Example:
```json
{"action":"login","username":"josh", "password":"sw@g4dAyz"}
 ```

### Returns:
* Logs into an account.
* A JSON encoded associative array with the following key-value pairs:
  * token:
    * The Session ID of the session maintaining the user data if the operation was successful.
* Example:
```json
{"status":"success","token":"asdf1234"}
```

## addVideo:
### Takes:
* action:
  * "addVideo"
* youtubeId
  * The Youtube ID of a video (for "https://www.youtube.com/watch?v=Du0XUOEIQ7Y" this would be "Du0XUOEIQ7Y").
* partyId:
  * The partyId of the party you would like to add the video to.
#### Example:
```json
{"action":"addVideo","youtubeId":"Du0XUOEIQ7Y","partyId":"1"}
 ```

### Returns:
* Adds a video to the MeNext database.
* A JSON encoded associative array with the following key-value pairs:
  * status:
    * "success" if the operation was successfull
    * -1 if the Youtube ID received was not a valid Youtube ID.
* Example:
```json
{"status":"success"}
```

## markVideoWatched:
### Takes:
* action:
  * "markVideoWatched"
* submissionId
  * The submission ID of a video in the MeNext database

#### Example:
```json
{"action":"markVideoWatched","submissionId":"4"}
 ```

### Returns:
* Marks a video as watched in the database if the user is admin
* A JSON encoded associative array with the following key-value pairs:
  * status:
    * "success" if the operation was successful
* Example:
```json
{"status":"success"}
```

## removeVideo:
### Takes:
* action:
  * "removeVideo"
* submissionId
  * The submission ID of a video in the MeNext database

#### Example:
```json
{"action":"removeVideo","submissionId":"4"}
 ```

### Returns:
* Marks a video as removed in the database if the user is admin or the user is the submitter of the video
* A JSON encoded associative array with the following key-value pairs:
  * status:
    * "success" if the operation was successful
* Example:
```json
{"status":"success"}
```