To get an access token you need a profile to use for basic authentication. So you need a username and password. That's it. Passwords get hashed in the database, its just basic auth so don't use your bank password.

## Request
POST <br>
https://wpshootingsapi.herokuapp.com/user

## Body Parameters

    {
    "name":"whatever you want",
    "password":"Not your bank password"
    }

And that's it. You should get a 200 and a message "New user created!!". Remember your credentials for later so you can get your token.


