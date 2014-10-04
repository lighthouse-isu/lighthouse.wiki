**Reference**: Docker Remote API [documentation](http://docs.docker.com/reference/api/docker_remote_api_v1.14/)

I wasn't sure of the best way to display my intentions with the apiary syntax, so I'm just putting the initial thoughts down here. We can certainly transfer it over later.

### Definitions
* `docker host` The server holding and running the docker containers currently deployed.

## Wrapper

From the discussions we've been having and the architecture we have settled upon, it seems like at it's core, our application handles the interface between multiple docker hosts and the client/user wishing to manage those hosts. For the sake of simplicity, the API could be a simple wrapper around the already defined Docker Remote API calls one may want to make. With that, I see the general form of a call in our app being something of the form:

```
{
   'host': 'mock.gce.com',
   'payload': { // docker request // }
}
```

Where the HTTP verbs used in our requests would have a one-to-one correspondence to those listed in the Docker Remote API documentation. So, for example, here's what a container create request may look like:

```
POST /api/v0/containers/create

{
    "host": "mock.gce.com",
    "payload": {
         "Hostname":"",
         "Domainname": "",
         "User":"",
         "Memory":0,
         "MemorySwap":0,
         "CpuShares": 512,
         "Cpuset": "0,1",
         "AttachStdin":false,
         "AttachStdout":true,
         "AttachStderr":true,
         "PortSpecs":null,
         "Tty":false,
         "OpenStdin":false,
         "StdinOnce":false,
         "Env":null,
         "Cmd":[
                 "date"
         ],
         "Image":"base",
         "Volumes":{
                 "/tmp": {}
         },
         "WorkingDir":"",
         "NetworkDisabled": false,
         "ExposedPorts":{
                 "22/tcp": {}
         },
         "RestartPolicy": { "Name": "always" }
    }
}
```
There could also be some meta-codes we return in the event of a bad host name or something of the sort. This request structure also leaves plenty of room for additional meta-information we may need to pass-along in the future.

## Instance Discovery

At the code jam on 10/3, we discussed the notion of "instance discovery" that would occur during the front-end startup. This area definitely needs a bit of research and discovery, but it seems like a good place to start in terms of needed information is an API like the following:

```
GET /api/v0/instances

{
    "gce": [
        {
            "host": "mock1.gce.com",
            "status": "up",
            "containers": 3
        },
        {
            "host": "mock2.gce.com",
            "status": "down", // no other information present since host is down
        }
    ],
    "aws": [
        ... (as above)
    ],
    "someOtherProvider": [ ... ]
}
```
Once the high level overview is presented to the client, we can pull out the needed host addresses for further querying via the wrapper API above.