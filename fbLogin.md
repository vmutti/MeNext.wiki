#Overview
logs the user into Facebook with a given access code.  This can be obtained through normal Facebook login on whatever device is being used.
# Takes:
* action:
  * "fbLogin"
* accessToken:
  * The Facebook access token obtained

## Example:
```json
{"action":"fbLogin","accessToken":"<really long string of characters from Facebook>"}
 ```

# Returns:
* nothing extra 

## Example:

```json
{"status":"success"}
```