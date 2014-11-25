The rtGovOps is a runtime framework for governance and operations in software-defined IoT cloud system. Generally, rtGovOps provides runtime mechanisms to enable executing _Operational Governance Processes_ in software-defined IoT cloud systems. This repository contains the current implementation of rtGovOps prototype. The main parts of the rtGovOps framework are:
* [The rtGovOps controller](#controller)
* [The rtGovOps agents](#agents)

Additionally, this repository contains a [_virtualized testbed_](https://github.com/tuwiendsg/GovOps/tree/master/Testbed-setup) (based on Docker containers) for software-defined IoT cloud systems and several [_demo applications_](https://github.com/tuwiendsg/GovOps/tree/master/Demo-applications).

### <a name="controller"></a> The rtGovOps controller

The rtGovOps controller represents a central
point of interaction with all available governance capabilities.
It provides a mediation layer that enables users
to interact with software-defined IoT cloud systems in a conceptually centralized
fashion, without explicitly worrying about the underlying IoT gateways or other IoT devices.

Internally, the governance controller
comprises several microservices. These are independently deployable services that expose REST API.
These services are mainly implemented in Java and Scala programming languages and they rely on proven 
technologies such as Spring Boot (Actuator) to define and manage exposed APIs. Most important services
include:[DeploymentManager and ProfileManager](/tuwiendsg/GovOps/tree/master/rtGovOps-controller/manager),
[APIManager and GovernanceScopeCoordinator](/tuwiendsg/GovOps/tree/master/rtGovOps-controller/apimanager) as well as the [ImageBuilder](/tuwiendsg/GovOps/tree/master/rtGovOps-controller/builder) and the [DependencyManager](/tuwiendsg/GovOps/tree/master/rtGovOps-controller/dms).

### <a name="agents"></a> The rtGovOps agents

TODO