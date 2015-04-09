**Note** ApplicationIds used in endpoints can be either names or Ids.  Application names are enforced to be unique.

### Create a new application
**Result**
 - The application "MyNewApplication" is created
 - The current user is given ownership of the application (permissions can be modified using `/users` endpoints)
 - The application is only started if the "Start" query parameter is set
 - If "ForcePull" is set, instances will be instructed to pull images before running.  Otherwise the endpoint will return an error if an instance is missing an image

```http
POST /applications/create?start=<Boolean>&forcePull=<Boolean>

{
    "Name" : "MyNewApplication",
    "Command" : { "... Docker command fields ..." },
    "Instances" : [
        "localbeacon.instance1",
        "localbeacon.instance2",
        "192.168.1.100:5000"
    ]
}
```

**Return Codes**
 - `200`: Request processed, check stream for errors
 - `400`: Missing or invalid parameter
 - `500`: Server error

### Start an application
**Note** the semantics are following [docker container start](https://docs.docker.com/reference/api/docker_remote_api_v1.14/#start-a-container)

```http
POST /applications/start/<Id>
```

**Return Codes**
 - `200`: Request processed, check stream for errors
 - `304`: Application already running
 - `403`: Current user is not authorized to edit application
 - `404`: Unknown application
 - `500`: Server error

### Stop an application

```http
POST /application/stops/<Id>
```

**Return Codes**
 - `200`: Request processed, check stream for errors
 - `304`: Application already stopped
 - `403`: Current user is not authorized to edit application
 - `404`: Unknown application
 - `500`: Server error

### Update an application
**Result**
 - "localbeacon.instance3" is added to the application and "localbeacon.instance1" is removed
 - All existing containers of the application are removed and recreated
 - The application resumes its original state (stopped or started)

**Note** 
 - If "Restart" is set, all instances containers are stopped and restarted
 - Otherwise if "Command" is not given, running containers will not be stopped (unless they are removed from the application of course)

```http
PUT /applications/update/<Id>?restart=<Boolean>

{
    "Command" : { "... Docker command fields ..." },
    "Add" : [ "localbeacon.instance3" ],
    "Remove" : [ "localbeacon.instance1" ]
}
```

**Return Codes**
 - `200`: Request processed, check stream for errors
 - `204`: Success, no deployment initiated
 - `403`: Current user is not authorized to edit application
 - `404`: Unknown application
 - `500`: Server error

## Revert an application
**Note**
 - If "Target" is >= 0 the application is reverted to the given Deployment Id.
 - If "Target" is < 0 the application is reverted by that many deployments
 - The default value of "Target" is -1

```http
POST /applications/<Id>/revert?target=<DeploymentId>&forcePull=<Boolean>
```

**Return Codes**
 - `200`: Request processed, check stream for errors
 - `400`: If `target >= 0`, target deployment is not associated with application.  Otherwise not enough deployments to perform a rollback.
 - `403`: Current user is not authorized to edit application
 - `404`: Unknown application or target
 - `500`: Server error

## List applications

```http
GET /applications/list
```

**Return Codes**
 - `200`: Success
 - `500`: Server error

Example response
**Note** 
 - "Date" may not be this nicely formatted, it depends how the database stores it
 - "Creator" refers to the user that created the latest deployment, not the original creator

```http
[
    {
        "Id" : 42,
        "Creator" : "admin@gmail.com",
        "Active" : true,
        "Date" : "03/14/15 9:26:53 PM"
    }
]
```

## Get application deployment history

**Note**
 - "Count" or fewer deployments are returned
 - Deployments occurring on or after "After" are returned
 - If neither are given, all deployments are returned
 - Both "Count" and "After" may be used in one request

```http
GET /applications/list/<Id>?count=<Integer>&after=<Date>
```

**Return Codes**
 - `200`: Success
 - `404`: Unknown application
 - `500`: Server error

Example response

**Note** 
 - "Id" refers to the DeploymentId, not the ApplicationId - these Ids may be used in reverts
 - These will likely come in a sorted order (either earliest or latest first, again depending on the database)

```http
[
    {
        "Id" : 42,
        "Creator" : "admin@gmail.com",
        "Date" : "03/14/15 9:26:53 PM",
        "Image" : "product:v1"
    },
    {
        "Id" : 41,
        "Creator" : "user@gmail.com",
        "Date" : "01/04/14 2:01:25 PM",
        "Image" : "product:v2"
    }
]
```