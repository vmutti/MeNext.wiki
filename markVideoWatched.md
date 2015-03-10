#Overview
Marks a video as watched(must be party owner)
# Takes:
* action:
  * "markVideoWatched"
* submissionId:
  * The unique submission ID of the video being marked.

## Example:
```json
{"action":"markVideoWatched","submissionId":"864"}
 ```

# Returns:
* nothing extra 

## Example:

```json
{"status":"success"}
```