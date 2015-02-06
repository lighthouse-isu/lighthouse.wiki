#<a name="TOP"></a>Lighthouse Remote API v0.2

**Note:** Prepend all endpoints with `/api/v0.2`

All endpoints listed in [v0.1](https://github.com/lighthouse/lighthouse/wiki/API-Design) are supported in addition to the following:

**Contents:**

1. [Beacons](#BEACONS)
    1. [Exposed endpoints](#BEACONS_ENDPOINTS)
    2. [Examples](#BEACONS_EXAMPLES)

##<a name="BEACONS"></a>Beacons API
###<a name="BEACONS_ENDPOINTS"></a>Exposed endpoints

These endpoints offer support for connecting to and updating running [beacon](https://github.com/lighthouse/beacon) instances

```http
POST /beacons/create HTTP/1.1
Content-Type: application/json

{
    "Address": "<Beacon address>",
    "Token": "<Beacon token>",
    "Users": ["email1@example.com", "..."]
}
```

```http
PUT /beacons/user/{Instance}/{Id} HTTP/1.1
```

```http
DELETE /beacons/user/{Instance}/{Id} HTTP/1.1
```

```http
PUT /beacons/token/{Instance} HTTP/1.1
Content-Type: application/json

"<Beacon Token>"
```

```http
PUT /beacons/address/{Instance}/{Address} HTTP/1.1
```

###<a name="BEACONS_EXAMPLES"></a>Examples:

**Connect to a new beacon**:

- The beacon is located at `example.com/mybeacon`
- Only the `admin@example.com` can access the beacon's token

Request:
```http
POST /beacons/create HTTP/1.1
Content-Type: application/json

{
    "Address": "example.com/mybeacon",
    "Token": "MY_TOKEN",
    "Users": ["admin@example.com"]
}
```

Response:
```http
HTTP/1.1 200 OK
```

**Authorize a new user to access a beacon's token**:

- The Docker instance is aliased as `mydockerinstance`
- The `user@example.com` is given access to the beacon's token

Request:
```http
PUT /beacons/user/mydockerinstance/user@example.com HTTP/1.1
```

Response:
```http
HTTP/1.1 200 OK
```

[[TOP](#TOP)]