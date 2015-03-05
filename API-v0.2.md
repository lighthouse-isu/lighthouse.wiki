#<a name="TOP"></a>Lighthouse Remote API v0.2

**Note:** Prepend all endpoints with `/api/v0.2`

All endpoints listed in [v0.1](https://github.com/lighthouse/lighthouse/wiki/API-v0.1) are supported in addition to the following:

**Contents:**

1. [Docker Control](#DOCKER)
    1. [Container creation](#CONTAINER_CREATION)
2. [Beacons](#BEACONS)
    1. [Exposed endpoints](#BEACONS_ENDPOINTS)
    2. [Examples](#BEACONS_EXAMPLES)
3. [Aliases](#ALIASES)
    1. [Exposed endpoints](#ALIASES_ENDPOINTS)
    2. [Examples](#ALIASES_EXAMPLES)

##<a name="DOCKER"></a>Docker Control API
###<a name="CONTAINER_CREATION"></a>Container Creation:
The docker API specifies an optional ***name*** query parameter for the `container/create` endpoint. Lighthouse requires this query parameter to be present in order to provide some future functionality.

That is, a container create call must be of the form
```json
GET /d/{HostAlias}/container/create?name={Name} HTTP/1.1
```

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
PUT /beacons/token/{Instance} HTTP/1.1
Content-Type: application/json

"<Beacon Token>"
```

```http
PUT /beacons/address/{Instance}/{Address} HTTP/1.1
```

```http
GET /beacons/list HTTP/1.1
```

```http
GET /beacons/list/{Address} HTTP/1.1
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
    "Alias": "MyBeacon",
    "Users": ["admin@example.com"]
}
```

Response:
```http
HTTP/1.1 200 OK
```

**Attempting to authorize a user to access an unknown beacon**:

Request:
```http
PUT /beacons/user/bad_docker_address/valid_user@example.com HTTP/1.1
```

Response:
```http
HTTP/1.1 400 BadRequest
databases: given key not found
```

**Requesting a list of known beacons**:

Request:
```http
GET /beacons/list HTTP/1.1
```

Response:
```http
HTTP/1.1 200 OK
[ 
    {
        "Alias" : "MyBeacon", 
        "Address" : "127.0.0.1:5002
    }
]
```

**Requesting a list of instances connected to the beacon at `127.0.0.1:5001`**:

Request:
```http
GET /beacons/list/127.0.0.1:5002 HTTP/1.1
```

Response:
```http
HTTP/1.1 200 OK
[
    {
        "Alias" : "MyBeacon.boot2docker",
        "InstanceAddress" : "127.0.0.1:5001/v1.12",
        "Name" : "boot2docker",
        "CanAccessDocker" : true,
        "BeaconAddress" : "127.0.0.1:5002"
    }
]
```
[[TOP](#TOP)]

##<a name="ALIASES"></a>Beacons API
###<a name="ALIASES_ENDPOINTS"></a>Exposed endpoints

```http
PUT /aliases/{Alias} HTTP/1.1

"Address"
```

###<a name="ALIASES_EXAMPLES"></a>Examples:

**Updating/creating a valid alias**:

Request:
```http
PUT /aliases/boot2docker HTTP/1.1

"127.0.0.1:5001/v1.12"
```

Response:
```http
HTTP/1.1 200 OK
```

**Updating/creating an invalid alias**:

Request:
```http
PUT /aliases/boot2docker HTTP/1.1

""
```

Response:
```http
HTTP/1.1 400 BadRequest
```

[[TOP](#TOP)]
