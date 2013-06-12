# Software Specifications

## Overall Architecture
Cloudfridge software architecture is based on the assumption that all the heavy lifting and computational power of the system is in the cloud infrastructure. Therefore, the embedded software in the hardware devices at the premises used to control and monitor the refrigeration equipment, is limited to provide efficient communication with the cloud infrastructure and nothing else.

On the other hand, the cloud software used in Cloudfridge is quite sophisticated and is composed of:
* Visible Energy's _Cometa_ cloud communication platform (www.cometa.io)
* _Meteor_ as data repository, including devices metadata
* _Astro_ the Cloudfridge-OS for executing control methods
* _Stardome_ as Web application support server and Cloudfridge development console
