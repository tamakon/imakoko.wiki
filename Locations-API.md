# About
Locations API manages location information used by "imakoko". location information is managed for telling their location each other. 
Locations API supports two method - `GET` and `POST`. see below for more detail.

# API Path
Locations API path is `api/locations/`. If you start up your server on http://localhost:3000/, then Locations API's URL is http://loalhost:3000/api/locations/

# POST location
Posts specified location into "imakoko" database and responses passcode of the specified location.
Accepts `application/json` and also produces `application/json`. The spec of request body and response body is follow.

## Request Body
|property|type|description|
|---|---|---|
|location|object|root of location information.|
|location.latitude|number|latitude that you want to post. (0<=latitude<=90)|
|location.longitude|number|longitude that you want to post. (0<=latitude<=180)|

### Exsample
```
{
  "location" {
    "latitude": 35.681167
    "longitude": 139.767052
  }
}
```

## Response Body
|property|type|description|
|---|---|---|
|passcode|string|The 'passcode' of the location consisting of four numbers. This passcode is used when You GET locations.|

### Example
```
{
  "passcode": "1234"
}
```
