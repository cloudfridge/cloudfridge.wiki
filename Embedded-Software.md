# Embedded Software Specifications

The Redshift embedded software is implemented in C and uses the [Broadcom Wiced SDK](http://www.broadcom.com/products/wiced/wifi/), the [FreeRTOS](http://www.freertos.org/) realtime executive, and the [LwIP](http://savannah.nongnu.org/projects/lwip/) TCP-IP stack. 

## Main Functions
Redshift embedded software is structured to perform the following functions:
* Acquire and store the WiFi parameters configuration
* Create and maintain a (secure) persistent connection with the _Cometa_ backend
* Execute remote commands to get and set board's attributes or properties

In _factory settings_ the board starts as a WiFi access point with the _Stardust Config_ network name. After connecting to the board using a WiFi enabled client device, the setup page is accessible with a browser. To connect to the board it is possible to setup the WiFi configuration parameters using [WPS] (http://en.wikipedia.org/wiki/Wi-Fi_Protected_Setup) or by selecting the network name from a list and entering the network password.

Once a WiFi configuration has been acquired, the credentials are stored in the DCT (Device Configuration Table) and used by the embedded software at boot time to connect to the specified network. After three failed attempts, the software will start the board as an access point to allow reconfiguration.

After connecting to the configured WiFi access point, the embedded software connects to the Cometa backend using the proper credentials and a two-way authentication process. It will then keep the connection persistent, retrying to connect every time the link is dropped for any reason.

After the connection is established, the embedded software main loop is entered and remote commands are received, executed and a response returned.

A parallel thread is collecting and sending upstream every 60 seconds, data acquired from all the sensors configured. The Cometa registry for Cloudfridge is configured for a Web-hook to receive all the data sent upstream from Redshift. The Web-hook is directly the upload URL for the [_sMAP Archiver_ Data Repository](https://github.com/cloudfridge/cloudfridge/wiki/sMAP-Data-Repository).

## Remote Commands
Commands and replies for the Redshift embedded software are JSON objects. Each reply contains also a status code and the device ID.

While commands are typically issued directly by AstroOS or Stardome, the Device Console in Stardome includes a Console API interface to enter commands from a browser and receive a response:

![Diagram](https://raw.github.com/cloudfridge/cloudfridge/master/docs/Device-Console-1.png)

### Configuration 
The configuration record is stored in the DCT and loaded at boot time. It contains a JSON object specifying the [device profile](https://github.com/cloudfridge/cloudfridge/wiki/sMAP-Data-Repository#device-profile) and how sensors and relays are associated to a symbolic name. 

The configuration object is an array of JSON objects, with one entry for each physical entity (sensor or actuator) that has a format exemplified by the following object:

    {
        "type": "sensor", 
        "name": "compressor_power", 
        "uuid": "2180322f-6999-4e89-8320-e2127ffc26d3", 
        "interface": "Built-in", 
        "channel": "1", 
        "model": "Built-in"
    }

The Device Console allows to enter a configuration using intuitive names and selection lists and generates Metadata for the device that include sensors and actuators interface and board connection details. From the Device Console a JSON configuration object is compiled for the user and sent to the device:

![Diagram](https://raw.github.com/cloudfridge/cloudfridge/master/docs/Device-Console-2.png)

Upon reception the Redshift embedded software updates its own DCT and internal configuration object. The DCT is persisted in the MCU internal flash memory.

One special command is used to list the serial numbers of all 1-Wire devices connected to the bus:

`{"get":"1wire"}`

The command returns the serial numbers of the 1-Wire devices connected:

    {
        "status": "200", 
        "device": "100007", 
        "reply": {
            "1wire:": [
                "10bc5289020800e4", 
                "102f548902080090", 
                "260c0e3601000054"
            ]
    }

Similarly, the following command returns the current configuration object:

`{"get":"config"}`

### Get Commands

### Set Commands
