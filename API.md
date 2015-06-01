The GovOps framework exposes APIs which have the following  general form:

    GET http://HOST_ADDRESS:8080/APIManager/mapper/invoke/{deviceId}/{capabilityId}/{methodName}/{arguments}?arg1={first-argument}&arg2={second-argument}&...

* The HOST_ADDRESS is the IP address where the rtGovOps framework is deployed (This part is omitted in the examples below, but should be added when sending requests :)).

* deviceId - The Id of the managed device (as specified when the device first registers with rtGovOps). For example, in our cloud-based test bed the deviceId is the combination of the host machine IP and the port mapping to Docker container, e.g., 10.99.0.102:9080 (here 9080 maps to container's 80). The meta-information about the all available devices can be accessed via:
`GET .../APIManager/governanceScope/globalScope/` _NOTE: Due to some encoding issues, always put the trailing "/"._

* capabilityId - The Id of capability that needs to be invoked. The list of available capabilities in a device can be retrieved via: `GET .../APIManager/mapper/invoke/{deviceId}/cManager/list/`

* methodName - Since some of the capabilities expose multiple functions such as 
`GET .../APIManager/mapper/{deviceId}/cStartStopSensor/[start|stop])`, the exact function (method) that needs to be invoked is specified with the methodName.

* arguments - These are the HTTP request parameter and it is used for the capabilities which expect some input arguments such as `GET .../APIManager/mapper/invoke/{deviceId}/cChangeSensorRate/update?interval=100`

