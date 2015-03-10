#Overview
Adds a video to a party's playlist.
# Takes:
* action:
  * "addVideo"
* partyId:
  * The partyId of the party the video is being added to (ex. for "https://menext.me?partyId=35" this would be "35")
* youtubeId:
  * The Youtube ID of a video (ex. for "https://www.youtube.com/watch?v=Du0XUOEIQ7Y" this would be "Du0XUOEIQ7Y").

## Example:
```json
{"action":"listVideos","partyId":"1","youtubeId":"9UTQHKVqr54"}
 ```

# Returns:
* nothing extra 

## Example:

```json
{"status":"success"}
```