## Naming:
### General(these apply unless stated otherwise):
* camelCase
* Fully spelled out unless on list of acceptable abbreviations
* Descriptive
* Specific (ie. youtubeVideo instead of video)

### Classes:
* All uppercase
* Example:
  * `DB`
  * `YOUTUBEVIDEO`

### Member variables:
* Start with underscore
* Example:
  * `_submitterId`
  * `_db`

### Functions:
* Nothing special
* Example:
  * `logIn()`
  * `createAccount()`

## Spacing:
* Two spaces
* Space after comma

## Functions:
* Space between words
* No space between function name and parenthesis
* Curly brackets on same line as function declaration
* Split lines between arguments if there are many.
* Function declaration examples:
```php
function functionName($arg1){
  contents of the function;
}
```

```php
function functionName2($arg1,
  $arg2,
  $arg3,
  $arg4,
  $arg5
){
  contents;
}
```

## MySQL:
* Use PDO’s
* Only PDO’s
* Prepare a statement with the name $stmt
* Add a line to a query.  Space is cheap
* Example query:
```mysql
	UPDATE
	  Submission s,
	  User u,
	  VideoParty vp,
	SET
	  s.wasPlayed=1
	WHERE
	  s.submissionId = :submissionId AND
	  s.videoPartyId = vp.vpid AND
	  u.userId = :userId;
```
* Sanitize any input string that does could possibly be dangerous
* When in doubt, sanitize it.  If it causes a problem, get a second opinion before you remove it.

### PHP:
* All data requests come into handler.php, this sorts out what functions to runs and returns the JSON encoded results
* Return the string “success” if there is no meaningful and safe thing to return to the client after successful execution.
* When things go wrong, return minimal information to the user.  Just failure or -1.  If there is information the client would need, send it but be careful
* Instead, print all errors to the error log using error_log(“error data”);
* Any page must include the header before the contents and the footer after.
