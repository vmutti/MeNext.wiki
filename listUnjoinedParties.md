# Overview:
* This call will return a list of parties that the current user has not joined.

# Takes:
* action:
  * "listUnjoinedParties"

## Example:
```json
{"action":"listUnjoinedParties"}
 ```

# Returns:
* An array of associative arrays describing parties the user has joined with the following key-value pairs as the value associated with the 'parties' key in the main array:
  * partyId:
    * The partyId of the party
  * name:
    * The name of the party
  * username:
    * The username of the user that created the party
  * passwordProtected:
    * 1 or 0 depending on whether the party requires a password to join

## Example:

```json
{"parties":[{"partyId":"5","name":"Open House","username":"kiana","passwordProtected":"0"},{"partyId":"9","name":"Graham Kaletsky","username":"Graham Kaletsky""passwordProtected":"0"},{"partyId":"13","name":"yhack","username":"Joshua Vittum Makinen""passwordProtected":"0"},{"partyId":"14","name":"study yo","username":"Andy Kakkaramadam""passwordProtected":"0"},{"partyId":"17","name":"Krusty Krab Pizza Party","username":"Jim Boulter""passwordProtected":"0"},{"partyId":"31","name":"Postering in the DCC","username":"Joshua Vittum Makinen""passwordProtected":"0"},{"partyId":"35","name":"Josh's place","username":"Joshua Vittum Makinen""passwordProtected":"0"},{"partyId":"49","name":"Tami's Party","username":"Tammy Vittum""passwordProtected":"0"},{"partyId":"50","name":"muzak","username":"Lou Kaletsky""passwordProtected":"0"},{"partyId":"53","name":"Power Grid","username":"Paul""passwordProtected":"0"},{"partyId":"64","name":"RCOS Hackathon","username":"seve""passwordProtected":"0"}],"status":"success"}
```