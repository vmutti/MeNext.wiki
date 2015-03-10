#Overview
* This call will return the current user's login status including the userId, facebook Id, and 

# Takes:
* action:
  * "loginStatus"

## Example:
```json
{"action":"loginStatus"}
 ```

# Returns:
* fbId:
  * The Facebook ID of the current user if the user is logged in with Facebook
* userId:
  * The userId of the current user
* logged:
  * 1 or 0 depending on whether the user is authenticated with MeNext

## Example:

```json
{"logged":1,"fbId":"10201426301738107","userId":"1","status":"success"}
```