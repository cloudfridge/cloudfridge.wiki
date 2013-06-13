# Cometa Cloud Infrastructure
Cloudfridge is using Visible Energy's _Cometa_ cloud infrastructure for real-time, secure 2-way communication between refrigerator control boards and the application server _Stardome_.

_Cometa_ is an edge server that maintains long-lived, bi-directional HTTP(S) connections to remote devices with a simple publish-subscribe interaction pattern. It offers a hosted API that is used by both the firmware in a device and in the application server that intends to communicate with the device.

A device that _subscribes_ to a registered _Cometa_ application allows the associated application server to securely send messages _published_ to the device's unique ID communication channel. A message received by the device results in a action by the device and in a response message, that is sent back to the _Cometa_ server and relayed to the application server in a synchronous HTTP operation. This way _Cometa_ delivers low-latency, one-to-one messages between your application server and enabled devices regardless of NAT and firewalls.

## Interaction Model
_Cometa_ can deliver a message from Web applications such as Cloudfridge front-end _Stardome_ or Cloudfridge OS _Astro_, to a remote refrigerator controller device behind a NAT at any time, not only in response to an HTTP request from the device. The data is delivered over a single, long-lived connection, opened when an authorized device subscribes to _Cometa_.

The following diagram shows the simple publish-subscribe interaction model of _Cometa_ with devices and the publishing application server:

![Interaction](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=CnBhcnRpY2lwYW50IERldmljZQAGDVdlYkFwcGxpY2F0aW9uACENQ29tZXRhCgAvBi0-AAkGOiBTdWJzY3JpYmUKbm90ZSByaWdodCBvZgA6ECAgICBTZXJ2ZXIgaGFzIG1lc3NhZ2UgZm9yAIB_CGVuZCBub3RlCgB2DgBgClB1Ymxpc2ggKAA2BykKAIENBi0-AIFDBjoADwsAfg4AgWIHICAgIFByb2NlcwB4CQBsCgCBSBAocmVzcG9ucwBcCwCCDw4AFg0AgVAsAFEIIGZyb20AgW0R&s=napkin)
