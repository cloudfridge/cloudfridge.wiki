# Cometa Cloud Infrastructure
Cloudfridge is using Visible Energy's proprietary _Cometa_ cloud infrastructure (www.cometa.io) for real-time, secure 2-way communication between refrigerator control boards and the Cloudfridge components. _Cometa_ is the communication backbone of a Cloudfridge because a refrigerator control board needs to communicate with all other Cloudfridge server-based components to work as expected.

_Cometa_ is an edge server that maintains long-lived, bi-directional HTTP(S) connections to remote devices with a simple publish-subscribe interaction pattern. It offers a hosted API that is used by both the firmware in a device and in the application server that intends to communicate with the device.

A device that _subscribes_ to a registered _Cometa_ application allows the associated application server to securely send messages _published_ to the device's unique ID communication channel. A message received by the device results in a action by the device and in a response message, that is sent back to the _Cometa_ server and relayed to the application server in a synchronous HTTP operation. This way _Cometa_ delivers low-latency, one-to-one messages between your application server and enabled devices regardless of NAT and firewalls.

## Interaction Model
_Cometa_ can deliver a message or a command from Web applications such as Cloudfridge front-end _Stardome_ or Cloudfridge OS _Astro_, to a remote refrigerator controller device behind a NAT at any time, not only in response to an HTTP request from the device. The data is delivered over a single, HTTP long-lived connection, opened when an authorized device subscribes to _Cometa_.

The following diagram shows the simple publish-subscribe interaction model of _Cometa_ with devices and the publishing application server:

![Interaction](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=CnBhcnRpY2lwYW50IERldmljZQAGDVdlYkFwcGxpY2F0aW9uACENQ29tZXRhCgAvBi0-AAkGOiBTdWJzY3JpYmUKbm90ZSByaWdodCBvZgA6ECAgICBTZXJ2ZXIgaGFzIG1lc3NhZ2UgZm9yAIB_CGVuZCBub3RlCgB2DgBgClB1Ymxpc2ggKAA2BykKAIENBi0-AIFDBjoADwsAfg4AgWIHICAgIFByb2NlcwB4CQBsCgCBSBAocmVzcG9ucwBcCwCCDw4AFg0AgVAsAFEIIGZyb20AgW0R&s=napkin)

## Use in Cloudfridge
The REST API is the way devices and application servers interact with the _Cometa_ edge server.

The _Cometa_ API is hosted at api.cometa.io and must be accessed via HTTP or HTTPS. Parameters are provided in the query string, with exception of the message in the publish HTTP POST method, that is in the POST body instead.

The firmware of a Cloudfridge refrigerator controller device, such as the Redshift board, connects to a _Cometa_ server at startup and keeps the connection open all the time. The firmware will send upstream sensors data readings at regular intervals upstream to _Cometa_, that is then configured to post it through a Webhook to the Cloudfridge data repository _sMAP Archiver_. A Redshift board needs also to receive messages from both the Cloudfridge OS _Astro_ and the user's front-end _Stardome_, execute commands contained in the messages and reply with meaningful data readings or status.

_Cometa_ is able to deliver messages and commands from a Cloudfridge server components to refrigerator controller boards and to receive a reply message in less than 40 milliseconds, even with hundred of thousands of devices simultaneously connected.

More info: [Cometa HTTP REST API.](https://github.com/cloudfridge/cloudfridge/wiki/Cometa-HTTP-REST-API)

