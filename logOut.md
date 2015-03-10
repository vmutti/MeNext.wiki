#Overview
* This call will destroy the current user's session(I know it could be "logout" to match "login" but I didn't write it like that originally.  Eventually I will make both valid.)

# Takes:
* action:
  * "logOut"

## Example:
```json
{"action":"logOut"}
 ```

# Returns:
* an extra header requesting that the client go to the home page

## Example:

```json
{"status":"success"}
```