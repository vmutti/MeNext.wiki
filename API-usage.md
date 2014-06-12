# General:
* All Data requests go through handler.php
* For testing purposes, you may use [this](http://vmutti.com/) which stays fairly up to date with the newest Github updates.
* To maintain the session, either have cookies enabled or send the session id(see login) as either a POST or GET variable called `token`

# GET Requests:
## listVideos:
### Takes:
* `action = listVideos`
* `token`(see General)

#### Example:
```json
{'action':'listVideos'}
```

### Returns:
* An JSON encoded array of associative arrays with the following key-value pairs:
* Example:

```json
[{"youtubeId":"qRuNxHqwazs","title":"Powerthirst","submissionId":"1","username":"admin"},
{"youtubeId":"DfFUjGwvfrU","title":"Say Anything - Hebrews W\/ Lyrics","submissionId":"2","username":"admin"},
{"youtubeId":"W45DRy7M1no","title":"Boom Goes the Dynamite","submissionId":"3","username":"admin"}]
```

# POST Requests: