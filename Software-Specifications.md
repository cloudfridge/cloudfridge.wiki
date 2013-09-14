# Software Specifications

## Overall Architecture
Cloudfridge software architecture is based on the choice of having in the cloud infrastructure all the heavy lifting and computational power of the system. The cloud software is structured in four main components, each of a certain complexity but all capable of being distributed on a number of server, and even on a cluster of multiple EC2 instances like in the case of the Kernel OS.

On the other hand, the embedded software in the Redshift boards used in the premises to control and monitor the refrigeration equipment, provides only and efficient and secure communication channel with the cloud infrastructure and other basic functions.

The cloud software used in Cloudfridge is distributed across the following components:
* [_Cometa_ Cloud Platform for device real-time communication](https://github.com/cloudfridge/cloudfridge/wiki/Cometa-Cloud-Infrastructure)
* [_sMAP Archiver_ Data Repository, sensor readings and devices metadata](https://github.com/cloudfridge/cloudfridge/wiki/sMAP-Data-Repository)
* _Astro_ the Cloudfridge OS Kernel for operating refrigeration systems
* _Stardome_ Web Application Server and hosting the Cloudfridge Development Console

## Architecture and Interaction Diagram
![Diagram](https://raw.github.com/cloudfridge/cloudfridge/master/docs/cloudfridge-sw-architecture.png)