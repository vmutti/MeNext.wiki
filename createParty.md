#Overview
Creates a new party with a given name and privacy settings.
# Takes:
## Required
* action:
  * "createParty"
* name:
  * The name of the party being created.

## Optional
* privacyId:
  * "0" (FULLY_PRIVATE)- this will set the party so that only people that have joined the party will be able to view or contribute to the playlist.
  * "1" (VIEW_ONLY)- this will set the party so that only people that have joined the party will be able contribute to the playlist but anyone can view it.
  * "2" (FULLY_PUBLIC)- this will set the party so that anyone will be able to view or contribute to the playlist
* password:
  * If this is not blank, the party will require a password to join.

## Example:
```json
{"action":"createParty","name":"sass slinging hackers","privacyId":"1","password":"s3cur3_p455"}
 ```

# Returns:
* partyId:
  * the party ID of the party that was created.

## Example:

```json
{"partyId":"35","status":"success"}
```