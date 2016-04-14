# Technology

Coinfide API uses POST HTTP(S) call to appropriate endpoints. POST body should contain raw JSON string (do not submit data using ```multipart``` of ```form-data``` encoding). The following headers are required:

* ```Content-Type: application/json```
* ```Authorization: Basic AUTHTOKEN```

Authorization token must be sent alongside all calls to API. On some methods (like receiving the token for the first time) the header must be passed even if no token is present yet (resulting in empty space, like ```Authorization: Basic ```, which is perfectly normal).

# Authentication, credentials and callbacks

You need API user and password to access the API. Both are different from your Merchant username and password and can be created in "Profile" &rarr; "Business details" &rarr; "API access" in your account dashboard.

After you have successfully acquired a token, you can call needed API methods.

There is one more type of credential - ```secret```, and it is used to validate Coinfide callbacks. See [Callback processing](Callback-processing) for details