Once you have a token you can access the actual data. 

## Request
GET <br>
https://wpshootingsapi.herokuapp.com/person

## Headers
    {
    "Accept" : "*/*",
    "Content-Type" : "application/json",
    "x-access-token" : "<JSON web token>"
    }

## Queries
Sending a GET request to /person will provide all records in the database in JSON format.

### Query by ID
A single/specific persons record can be requested with /person/\<id>.
These ID's correlate to the ID provided by Washington Post's database and are not in consecutive order and should not be used to iterate through the database.

### Parameterized Query:
Using /person/params?\<query parameters> requests can be filtered with the following fields:
* age : int
* armed : bool
* body_camera : bool
* city : string
* flee : bool
* gender : string
* is_geocoding_exact : bool
* manner_of_death : string
* name : string
* race : string
* signs_of_mental_illness : bool
* state : string
* threat_level : string

You can mix and match these parameters however you like. For example, to get all fatal police shootings in Los Angeles, CA you would use <br>
https://wpshootingsapi.herokuapp.com/person/params?state=CA&city=Los%20Angeles