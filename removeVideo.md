#Overview
Marks a video as watched(must be party owner or submitter)
# Takes:
* action:
  * "removeVideo"
* submissionId:
  * The unique submission ID of the video being removed.

## Example:
```json
{"action":"removeVideo","submissionId":"864"}
 ```

# Returns:
* nothing extra 

## Example:

```json
{"status":"success"}
```