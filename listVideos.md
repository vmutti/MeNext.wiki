# listVideos:
## Takes:
* action:
  * 'listVideos'
* partyId:

### Example:
```json
{"action":"listVideos","partyId":"1"}
 ```

## Returns:
* An array of associative arrays describing videos queued to play with the following key-value pairs as the value associated with the 'videos' key in the main array:
  * youtubeId:
    * The Youtube ID of a video (ex. for "https://www.youtube.com/watch?v=Du0XUOEIQ7Y" this would be "Du0XUOEIQ7Y").
  * title:
    * The title for a video.
  * thumbnail
    * URL of the thumbnail of the video on YouTube
  * submissionId:
    * The unique id for a video in the MeNext database.
  * username:
    * The username of the user that submitted the video to MeNext
  * rating:
    * The total vote standing of the video
  * userRating:
    * The vote that the current user made on the video

### Example:

```json
{"status":"success","videos":[{"youtubeId":"qRuNxHqwazs","title":"Powerthirst","submissionId":"1","username":"admin","rating":null,"userRating":null},
{"youtubeId":"DfFUjGwvfrU","title":"Say Anything - Hebrews W\/ Lyrics","submissionId":"2","username":"admin","rating":null,"userRating":null},
{"youtubeId":"W45DRy7M1no","title":"Boom Goes the Dynamite","submissionId":"3","username":"admin","rating":null,"userRating":null}]}
```