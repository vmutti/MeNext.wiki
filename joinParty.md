#Overview
Joins party with a given party ID.
# Takes:
## Required
* action:
  * "joinParty"
* partyId:
  * The party ID of the party being created.

## Optional
* password:
  * This password must match the password used in the creation of the party to join.  If there is no password, this can be blank or missing.

## Example:
```json
{"action":"joinParty","partyId":"35","password":"s3cur3_p455"}
 ```

# Returns:
* nothing extra

## Example:

```json
{"status":"success"}
```