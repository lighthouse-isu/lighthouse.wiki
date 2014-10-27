#Lighthouse Remote API v0.1

##Docker Control API
### Docker requests
**Note:** Prepend all endpoints with `/api/v0.1`

These endpoints forward a request to a Docker instance. Note that:
* The `hostAlias` parameter serves as a lookup to the instance’s address.
* The `dockerEndpoint` parameter is exactly the request which is sent to the Docker instance.
* The `payload` JSON field is exactly the HTTP request body which is sent to the Docker instance.

See the [Docker API](http://docs.docker.com/reference/api/docker_remote_api_v1.14/) for a full list of Docker endpoints.
***
```
GET /{hostAlias}/d/{dockerEndpoint} HTTP/1.1
```
***
```
POST /{hostAlias}/d/{dockerEndpoint} HTTP/1.1
Content-Type: application/json

{
    "payload": <Docker Request Body>
}
```
***
```
PUT /{hostAlias}/d/{dockerEndpoint} HTTP/1.1
Content-Type: application/json

{
    "payload": <Docker Request Body>
}
```
***
```
DELETE /{hostAlias}/d/{dockerEndpoint} HTTP/1.1
```
***
###Docker responses:
The server will return one of two categories of responses:
* Status code in the 200 range – these are success responses and return exactly the Docker response.
* Status code in the 300-500 range – these are error responses and return a JSON error message:
  + `error`: The source of the error. For example: `docker`, `control`, `postgres`, etc.
  + `message`: An explanation of the error.

###Examples

**A successful GET request**:

Request:
```
GET /a_valid_host/d/version HTTP/1.1
```
Response:
```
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
```
POST /a_valid_host/d/containers/create HTTP/1.1

{
    "payload": <Docker Create Body>
}
```
Response:
```
HTTP/1.1 201 Created
Content-Type: application/json

{ 
    "Id":"e90e34656806",
    "Warnings":[]
}
```
**A failed request to an invalid Docker endpoint**

Request:
```
GET /valid_host/d/bad_endpoint HTTP/1.1
```
Response:
```
HTTP/1.1 404 Not Found
Content-Type: application/json

{ 
    "error":"docker",
    "message":"404 Not Found"
}
```
**A failed request to an invalid host**

Request:
```
GET /bad_host/d/valid_endpoint HTTP/1.1
```
Response:
```
HTTP/1.1 500 Internal Server Error
Content-Type: application/json

{ 
    "error":"control",
    "message":"GET request failed"
}
```
**A failed request to a valid endpoint with a server error**

Request:
```
GET /valid_host/d/valid_endpoint HTTP/1.1
```
Response:
```
HTTP/1.1 500 Internal Server Error
Content-Type: application/json

{ 
    "error":"postgres",
    "message":"Database lookup failed"
}
```