# Software Specifications

## Overall Architecture
Cloudfridge software architecture is based on the assumption that all the heavy lifting and computational power of the system is in the cloud infrastructure. Therefore, the embedded software in the hardware devices at the premises used to control and monitor the refrigeration equipment, is limited to provide efficient communication with the cloud infrastructure and nothing else.

On the other hand, the cloud software used in Cloudfridge is quite sophisticated and is composed of:
* Visible Energy's _Cometa_ **Cloud Platform** for real-time communication (www.cometa.io)
* _Meteor_ as **Data Repository**, sensor readings and devices metadata
* _Astro_ the Cloudfridge **OS Kernel** for operating refrigeration systems
* _Stardome_ as **Web Application Server** and hosting the Cloudfridge **Development Console**
