# Embedded Software Specifications

The Redshift embedded software is implemented in C and uses the [Broadcom Wiced SDK](http://www.broadcom.com/products/wiced/wifi/) and the [FreeRTOS](http://www.freertos.org/) realtime executive and the [LwIP](http://savannah.nongnu.org/projects/lwip/) TCP-IP stack. 

## Main Functions
Redshift embedded software is structured to perform the following functions:
* Acquire and store the WiFi parameters configuration
* Create and maintain a (secure) persistent connection with the _Cometa_ backend
* Execute remote commands to get and set board's attributes or properties

In "factory settings" the board starts as a WiFi access point with the "Stardust Config" network name. After connecting to the board using a WiFi enabled client device, the setup page is accessible with a browser. To connect to the board it is possible to setup the WiFi configuration parameters using [WPS] (http://en.wikipedia.org/wiki/Wi-Fi_Protected_Setup) or by selecting the network name from a list and entering the network password.

Once a WiFi configuration has been acquired, the credentials are stored in the DCT (Device Configuration Table) and used by the embedded software at boot time to connect to the specified network. After three failed attempts, the software will start the board as an access point to allow reconfiguration.



## Remote Commands
Configuration ("config", "1wire")
Get
Set