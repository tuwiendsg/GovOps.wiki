### TODO
This is only for local deployment. For our testbed see: TODO 

Requires Docker installation. Optional MQTT brocker.

Provided tools are:
* SensorGatewaytool
* AddSensorToGateway 
* RunContainer

Steps:

    ./SensorGatewayUtil.sh gateway -i

* provide name e.g., my_gateway
* provide GovOps IP 
* provide meta data

The rest can be default for most usecases.

    ./AddSensorToGateway.sh s1 my_gateway -m MQTT_BROKER_IP

Next build base image for my_gateway

    cd iCOMOT-simulated-devices/gateways/my_gateway/
    sudo docker build -t gateway/my_gateway .

Run st gateway my_gateway and sensor s1
    ./runContainer.sh HOST_PORT my_gateway

You should be now able to see my_gateway at:

    http://localhost:8080/APIManager/governanceScope/globalScope/






