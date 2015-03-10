#Overview
Votes up or down for a video in a party
# Takes:
* action:
  * "vote"
* submissionId:
  * The unique submission ID of the video being voted on.
* direction:
  * 1, 0, or -1 depending on what the user would like their vote value for a video to be.

## Example:
```json
{"action":"vote","submissionId":"864","direction":"1"}
 ```

# Returns:
* nothing extra 

## Example:

```json
{"status":"success"}
```