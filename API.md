### General APIs structure

The GovOps framework exposes APIs which have the following  general form:

    GET http://HOST_ADDRESS:8080/APIManager/mapper/invoke/{deviceId}/{capabilityId}/{methodName}/{arguments}?arg1={first-argument}&arg2={second-argument}&...

* The HOST_ADDRESS is the IP address where the rtGovOps framework is deployed (This part is omitted in the examples below, but should be added when sending requests :)).

* _deviceId_ - The Id of the managed device (as specified when the device first registers with rtGovOps). For example, in our cloud-based test bed the deviceId is the combination of the host machine IP and the port mapping to Docker container, e.g., 10.99.0.102:9080 (here 9080 maps to container's 80). The meta-information about the all available devices can be accessed via:
`GET.../APIManager/governanceScope/globalScope/` _NOTE: Due to some encoding issues, always put the trailing "/"._

* _capabilityId_ - The Id of capability that needs to be invoked. The list of available capabilities in a device can be retrieved via: `GET.../APIManager/mapper/invoke/{deviceId}/cManager/list/`

* _methodName_ - Since some of the capabilities expose multiple functions such as 
`GET.../APIManager/mapper/{deviceId}/cStartStopSensor/[start|stop])`, the exact function (method) that needs to be invoked is specified with the methodName.

* _arguments_ - These are the HTTP request parameter and it is used for the capabilities which expect some input arguments such as `GET.../APIManager/mapper/invoke/{deviceId}/cChangeSensorRate/update?interval=100`

* Currently all the API calls return application/json.

The GovOps framework also supports working with generic _governance scopes_ in order to enable flexible definitions within the governance processes without referencing individual devices. The general API call will have the following structure:

### Working with generic governance scopes
    GET http://HOST_ADDRESS:8080/APIManager/governanceScope/invokeScope/{predicates}/{capabilityId}/{methodName}/{arguments}?arg1={first-argument}&arg2={second-argument}&...

* _predicats_ - The predicates are specified by supplying key/value pairs that need to be present in devices meta-data. As shown in the following example multiple key/value pair can be provided, by concatenating them with "&"  
`type=FM5300&location=golfcourse-1`.
* The rest of the path parameters have the same meaning as described in the previous section.