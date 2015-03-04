#<a name="TOP"></a>Lighthouse Remote API

**Note:** Prepend all endpoints with `/api/v0.2`

**Contents:**

1. [Docker Control](#DOCKER)
    1. [Exposed endpoints](#DOCKER_ENDPOINTS)
    2. [Container creation](#CONTAINER_CREATION)
    3. [Examples](#DOCKER_EXAMPLES)
2. [Authentication](#AUTH)
    1. [Exposed endpoints](#AUTH_ENDPOINTS)
    2. [Examples](#AUTH_EXAMPLES)
3. [Users and Permissions](#USERS)
    1. [Exposed endpoints](#USERS_ENDPOINTS)
    2. [Examples](#USERS_EXAMPLES)
4. [Providers (Deprecated)](#PROVIDERS)
    1. [Exposed endpoints](#PROVIDER_ENDPOINTS)
    2. [Examples](#PROVIDER_EXAMPLES)
5. [Beacons](#BEACONS)
    1. [Exposed endpoints](#BEACONS_ENDPOINTS)
    2. [Examples](#BEACONS_EXAMPLES)
6. [Aliases](#ALIASES)
    1. [Exposed endpoints](#ALIASES_ENDPOINTS)
    2. [Examples](#ALIASES_EXAMPLES)

##<a name="DOCKER"></a>Docker Control API
###<a name="DOCKER_ENDPOINTS"></a>Exposed endpoints

These endpoints forward a request to a Docker instance. Note that:
* The `HostAlias` parameter serves as a lookup to the instance’s address.
* The `DockerEndpoint` parameter is exactly the request which is sent to the Docker instance.
* The `Payload` JSON field is exactly the HTTP request body which is sent to the Docker instance.

See the [Docker API](http://docs.docker.com/reference/api/docker_remote_api_v1.14/) for a full list of Docker endpoints.
```json
GET /{HostAlias}/d/{DockerEndpoint} HTTP/1.1
```
```json
POST /{HostAlias}/d/{DockerEndpoint} HTTP/1.1
Content-Type: application/json

{
    "Payload": "<Docker Request Body>"
}
```
```json
PUT /{HostAlias}/d/{DockerEndpoint} HTTP/1.1
Content-Type: application/json

{
    "Payload": "<Docker Request Body>"
}
```
```json
DELETE /{HostAlias}/d/{DockerEndpoint} HTTP/1.1
```
###Responses:
The server will return one of two categories of responses:
* Status code in the 200 range – these are success responses and return exactly the Docker response.
* Status code in the 300-500 range – these are error responses and return a JSON error message:
  + `Error`: The source of the error. For example: `docker`, `control`, `postgres`, etc.
  + `Message`: An explanation of the error.

###<a name="CONTAINER_CREATION"></a>Container Creation:
The docker API specifies an optional ***name*** query parameter for the `container/create` endpoint. Lighthouse requires this query parameter to be present in order to provide some future functionality.

That is, a container create call must be of the form
```json
GET /{HostAlias}/d/container/create?name={Name} HTTP/1.1
```

###<a name="DOCKER_EXAMPLES"></a>Examples:

**A successful GET request**:

Request:
```json
GET /a_valid_host/d/version HTTP/1.1
```
Response:
```json
HTTP/1.1 200 OK
Content-Type: application/json

{ 
    "ApiVersion":"1.12",
    "Arch":"amd64",
    "GitCommit":"990021a",
    "GoVersion":"go1.2.1",
    "KernelVersion":"3.13.0-37-generic",
    "Os":"linux",
    "Version":"1.0.1"
}
```
**A successful POST request**

Request:
```json
POST /a_valid_host/d/containers/create HTTP/1.1

{
    "Payload": "<Docker Create Body>"
}
```
Response:
```json
HTTP/1.1 201 Created
Content-Type: application/json

{ 
    "Id":"e90e34656806",
    "Warnings":[]
}
```
**A failed request to an invalid Docker endpoint**

Request:
```json
GET /valid_host/d/bad_endpoint HTTP/1.1
```
Response:
```json
HTTP/1.1 404 Not Found
Content-Type: application/json

{ 
    "Error":"docker",
    "Message":"404 Not Found"
}
```
**A failed request to an invalid host**

Request:
```json
GET /bad_host/d/valid_endpoint HTTP/1.1
```
Response:
```json
HTTP/1.1 500 Internal Server Error
Content-Type: application/json

{ 
    "Error":"control",
    "Message":"GET request failed"
}
```
**A failed request to a valid endpoint with a server error**

Request:
```json
GET /valid_host/d/valid_endpoint HTTP/1.1
```
Response:
```json
HTTP/1.1 500 Internal Server Error
Content-Type: application/json

{ 
    "Error":"postgres",
    "Message":"Database lookup failed"
}
```
[[TOP](#TOP)]

##<a name="AUTH"></a>Authentication API
###<a name="AUTH_ENDPOINTS"></a>Exposed endpoints
```json
POST /login HTTP/1.1
Content-Type: application/json

{
    "Email":"<Email>",
    "Password":"<Password>"
}
```
```json
GET /logout HTTP/1.1
```
###<a name="AUTH_EXAMPLES"></a>Examples:

**Successfully log into the application:**
```json
POST /login HTTP/1.1

{
    "Email":"my_email@example.com",
    "Password":"correct_password"
}
```
Response:
```json
HTTP/1.1 200 OK
Content-Type: application/json

true
```
**Log in failure due to bad account information:**

Request:
```json
POST /login HTTP/1.1

{
    "Email":"my_email@example.com",
    "Password":"wrong_password"
}
```
Response:
```json
HTTP/1.1 200 OK
Content-Type: application/json

false
```
**Log out of the application:**

Request:
```json
GET /logout HTTP/1.1
```
Response:
```json
HTTP/1.1 200 OK
Content-Type: application/json
```
[[TOP](#TOP)]

##<a name="USERS"></a>Users and Permissions
###<a name="USERS_ENDPOINTS"></a>Exposed endpoints
```json
GET /users/permissions/vms
```

###<a name="USERS_EXAMPLES"></a>Examples
**List VMs user is allowed to control (must be logged in)**

Request:
```json
GET /users/permissions/vms HTTP/1.1
```
Response:
```json
HTTP/1.1 200 OK
Content-Type: application/json

["172.72.12.1/v1.12"]
```

[[TOP](#TOP)]

##<a name="PROVIDERS"></a>Providers _(Deprecated)_

###<a name="PROVIDER_ENDPOINTS"></a>Exposed endpoints
```json
GET /provider/vms HTTP/1.1
```
```json
GET /provider/which HTTP/1.1
```

##<a name="PROVIDER_EXAMPLES"></a>Examples

**List VM instances**

Request:
```json
GET /provider/vms HTTP/1.1
```
Response:
```json
HTTP/1.1 200 OK
Content-Type: application/json
[
    {
        "Name": "dreamy-hoover",
        "Address": "10.240.199.178",
        "Port": "2375",
        "Version": "v1",
        "CanAccessDocker": true
    },
    {
        "Name": "registry-ricky",
        "Address": "10.240.224.189",
        "Port": "2375",
        "Version": "v1",
        "CanAccessDocker": false
    },
    {
        "Name": "sleepy-franklin",
        "Address": "10.240.138.7",
        "Port": "2375",
        "Version": "v1",
        "CanAccessDocker": false
    }
]

```

**List Detected Provider**

Request:
```json
GET /provider/which HTTP/1.1
```
Response:
```json
HTTP/1.1 200 OK
Content-Type: application/json

"gce"
```

[[TOP](#TOP)]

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
[ "127.0.0.1:5002" ]
```

**Requesting a list of instances connected to the beacon at `127.0.0.1:5001`**:

Request:
```http
GET /beacons/list/127.0.0.1:5002 HTTP/1.1
```

Response:
```http
HTTP/1.1 200 OK
[ "127.0.0.1:5001/v1.12" ]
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