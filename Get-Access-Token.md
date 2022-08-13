To make any requests to the actual database, you need to get an access token. This is just Basic Auth, requiring your username and password.

## Request
GET <br>
https://wpshootingsapi.herokuapp.com/login

## Headers
Authorization: Basic username password

A successful request will provide a JSON web token in the response body. This token is good for 30 minutes before needing to be renewed.