# listVideos:
## Takes:
* action:
  * "listVideos"
* partyId:
  * The partyId of the party being requested (ex. for "https://menext.me?partyId=35" this would be "35")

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
  *submitterId:
    * The unique id for the MeNext user who submitted this video to the party.
  * username:
    * The username of the user that submitted the video to MeNext
  * started:
    * 1 or 0 depending on whether this video has started playing.
  * rating:
    * The total vote standing of the video
  * userRating:
    * The vote that the current user made on the video
  * canRemove:
    * 1 or 0 depending on whether the requesting user has permissions to remove this video from the playlist

### Example:

```json
{"videos":[{"youtubeId":"7-NOZU2iPA8","title":"Jesus Is My Friend by Sonseed","thumbnail":"https:\/\/i.ytimg.com\/vi\/7-NOZU2iPA8\/default.jpg","submissionId":"53","submitterId":"1","username":"Joshua Vittum Makinen","started":"1","rating":"1","userRating":"1","canRemove":"1"},{"youtubeId":"qRuNxHqwazs","title":"Powerthirst","thumbnail":"https:\/\/i.ytimg.com\/vi\/qRuNxHqwazs\/default.jpg","submissionId":"54","submitterId":"1","username":"Joshua Vittum Makinen","started":"0","rating":"1","userRating":"1","canRemove":"1"},{"youtubeId":"4yk4lp2GTdE","title":"LISA- Don't Stop Or We'll Die (Paul Rust, Harris Wittels, Michael Cassady)","thumbnail":"https:\/\/i.ytimg.com\/vi\/4yk4lp2GTdE\/default.jpg","submissionId":"55","submitterId":"1","username":"Joshua Vittum Makinen","started":"0","rating":"1","userRating":"1","canRemove":"1"}],"status":"success"}
```