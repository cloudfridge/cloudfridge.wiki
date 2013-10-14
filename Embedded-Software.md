# Embedded Software Specifications

The Redshift embedded software is implemented in C and uses the [Broadcom Wiced SDK](http://www.broadcom.com/products/wiced/wifi/), the [FreeRTOS](http://www.freertos.org/) realtime executive, and the [LwIP](http://savannah.nongnu.org/projects/lwip/) TCP-IP stack. 

## Main Functions
Redshift embedded software is structured to perform the following functions:
* Acquire and store the WiFi parameters configuration
* Create and maintain a (secure) persistent connection with the _Cometa_ backend
* Execute remote commands to get and set board's attributes or properties
* Cyclic upload of sensor reading to the sMAP Archiver Data Repository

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

The configuration object is an array of JSON objects, with one entry for each physical entity (sensor or actuator) that has a format exemplified by the following object (one entry in the array):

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

A special command is used to obtain the serial numbers of all 1-Wire devices connected to the bus:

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

    {
        "status": "200", 
        "device": "100003", 
        "reply": {
            "config": [
                {
                    "type": "actuator", 
                    "name": "compressor_relay", 
                    "uuid": "c1adcd29-8fab-48c3-b43e-444b3e3cc681", 
                    "channel": "1"
                }, 
                {
                    "type": "sensor", 
                    "name": "evaporator_temperature", 
                    "uuid": "bddfcf20-378e-4c7a-91f6-0fc9400b8d7c", 
                    "interface": "1-Wire", 
                    "serial": "10b94d890208001c", 
                    "model": "T-Sensor"
                }, 
                {
                    "type": "sensor", 
                    "name": "fan_power", 
                    "uuid": "6ee67972-3dee-4ae9-a8f2-dcb9772dbf97", 
                    "interface": "Built-in", 
                    "channel": "2"
                }, 
                {
                    "type": "sensor", 
                    "name": "cabin_temperature", 
                    "uuid": "98ef8bb1-1052-4b3f-8459-164ec156a1a8", 
                    "interface": "1-Wire", 
                    "serial": "10e250890208005a", 
                    "model": "T-Sensor"
                }, 
                {
                    "type": "sensor", 
                    "name": "ambient_humidity", 
                    "uuid": "922417d4-bb1c-4edd-8e1d-712d89dee63f", 
                    "interface": "1-Wire", 
                    "serial": "26cb5236010000fa", 
                    "model": "TH-Sensor"
                }, 
                {
                    "type": "sensor", 
                    "name": "compressor_power", 
                    "uuid": "96cda2c3-2f25-4bbb-b941-7ce06ed26e9f", 
                    "interface": "Built-in", 
                    "channel": "1"
                }, 
                {
                    "type": "sensor", 
                    "name": "ambient_temperature", 
                    "uuid": "7427f21e-7fd3-4f09-b6fe-1e542d4459a0", 
                    "interface": "1-Wire", 
                    "serial": "26cb5236010000fa", 
                    "model": "TH-Sensor"
                }, 
                {
                    "type": "actuator", 
                    "name": "fan_relay", 
                    "uuid": "faa8939b-1538-4455-b14a-ed7c22cf17a2", 
                    "channel": "2"
                }
            ]
        }
    }

### Metadata and Configuration

An example of sensor's metadata, as stored in the [Archiver Data Repository ARD](https://github.com/cloudfridge/cloudfridge/wiki/sMAP-Data-Repository), and specifying a sensor is:

    {
        "Path": "/cloudfridge/100003/cabin_temperature", 
        "uuid": "98ef8bb1-1052-4b3f-8459-164ec156a1a8", 
        "Properties": {
            "Timezone": "America/Los_Angeles", 
            "UnitofMeasure": "Deg C", 
            "ReadingType": "double"
        }, 
        "Metadata": {
            "SourceName": "cabin_temperature", 
            "User": {
                "Name": "Marco Graziano", 
                "Email": "marco@visiblenergy.com"
            }, 
            "Device": {
                "MAC": "00:09:84:10:00:03", 
                "Version": "1.0", 
                "Model": "Redshift", 
                "DeviceID": "100003", 
                "Name": "Lab Testbench"
            }, 
            "Sensor": {
                "Interface": "1-Wire", 
                "Model": "T-Sensor", 
                "SerialNumber": "10e250890208005a", 
                "Channel": "N/A"
            }, 
            "Refrigerator": {
                "Volume": "1", 
                "Model": "Test Bench", 
                "Type": "Reach-in Cooler", 
                "Power": "1/2", 
                "Manufacturer": "Visible Energy"
            }, 
            "Location": {
                "City": "Palo Alto", 
                "Description": "Office", 
                "Zip": "94303", 
                "Lon": "-122.118124", 
                "State": "California", 
                "Street": "2666 East Bayshore Road, Suite A", 
                "Lat": "37.444889"
            }
        }
    }

The corresponding entry in the configuration object stored in the Redshift DCT is:

    {
        "type": "sensor", 
        "name": "cabin_temperature", 
        "uuid": "98ef8bb1-1052-4b3f-8459-164ec156a1a8", 
        "interface": "1-Wire", 
        "serial": "10e250890208005a", 
        "model": "T-Sensor"
    }

The embedded software is only aware of the presence of the sensor and only the relevant metadata are included in the configuration: the sensor uuid identified a data source and it is used when posting data upstream to the sMAP Data Repository; the remaining information is needed by the low-level driver to access the sensor (interface type, serial number, model name).

### Get Commands

A remote get command receives sensors or relay state information in the reply:

![Diagram](https://raw.github.com/cloudfridge/cloudfridge/master/docs/Device-Console-5.png)

All get commands have the same syntax:

`{"get":"<sensor_or_actuator>"}`

Each entry in the Device Metadata and therefore in the Redshift configuration, can be used as parameter of the get command. While a sensor will return an actual reading, a relay will return 0 if it is in the "OFF" position and 1 when is "ON".

List of sensors:
- cabin_temperature
- evaporator_temperature
- ambient_temperature
- ambient_humidity
- compressor_power
- fan_power
- defrost_power
- light_power
- total_power
- door_counter
- cabin_humidity
- compressor_relay
- fan_relay
- defrost_relay
- aux_relay

In addition to the sensors and actuators commands, the following two get commands are also implemented:

`{"get":"status"}` that returns a board status:

    {
        "status": "200", 
        "device": "100003", 
        "reply": {
            "status": "OK", 
            "description": "Device connected", 
            "systime": "1379194363"
        }
    }

`{"get":"all"}` that returns a reading of all sensors and actuators in the format used to upload data to the sMAP Data Repository:

    {
        "status": "200", 
        "device": "100003", 
        "reply": {
            "/cloudfridge/100003/evaporator_temperature": {
                "Readings": [
                    [
                        1379194446000, 
                        14.31
                    ]
                ], 
                "uuid": "bddfcf20-378e-4c7a-91f6-0fc9400b8d7c"
            }, 
            "/cloudfridge/100003/fan_power": {
                "Readings": [
                    [
                        1379194446000, 
                        0
                    ]
                ], 
                "uuid": "6ee67972-3dee-4ae9-a8f2-dcb9772dbf97"
            }, 
            "/cloudfridge/100003/cabin_temperature": {
                "Readings": [
                    [
                        1379194446000, 
                        22.38
                    ]
                ], 
                "uuid": "98ef8bb1-1052-4b3f-8459-164ec156a1a8"
            }, 
            "/cloudfridge/100003/ambient_humidity": {
                "Readings": [
                    [
                        1379194446000, 
                        33.53
                    ]
                ], 
                "uuid": "922417d4-bb1c-4edd-8e1d-712d89dee63f"
            }, 
            "/cloudfridge/100003/compressor_power": {
                "Readings": [
                    [
                        1379194446000, 
                        0
                    ]
                ], 
                "uuid": "96cda2c3-2f25-4bbb-b941-7ce06ed26e9f"
            }, 
            "/cloudfridge/100003/ambient_temperature": {
                "Readings": [
                    [
                        1379194446000, 
                        24.47
                    ]
                ], 
                "uuid": "7427f21e-7fd3-4f09-b6fe-1e542d4459a0"
            }, 
            "/cloudfridge/100003/compressor_relay": {
                "Readings": [
                    [
                        1379194446000, 
                        0
                    ]
                ], 
                "uuid": "c1adcd29-8fab-48c3-b43e-444b3e3cc681"
            }, 
            "/cloudfridge/100003/fan_relay": {
                "Readings": [
                    [
                        1379194446000, 
                        0
                    ]
                ], 
                "uuid": "faa8939b-1538-4455-b14a-ed7c22cf17a2"
            }
        }
    }

### Set Commands

The set commands are used to set an actuator to be ON or OFF.

![Diagram](https://raw.github.com/cloudfridge/cloudfridge/master/docs/Device-Console-4.png)

All set commands have the same syntax:

`{"set":"<actuator>", "value":"[ON | OFF]"}`

List of actuators:

- compressor_relay
- fan_relay
- defrost_relay
- aux_relay

A special _set all_ command is also implemented:

`{"set":"relays_all", "value":"off"}`

    {
        "status": "200", 
        "device": "100003", 
        "reply": {
            "relays_all": "OFF"
        }
    }

## sMAP Data Upload

The cyclic data upload consist of a JSON object reporting readings from all the sensors in the current configuration record, the UUID of the sensor and a timestamp for each data source, according to the data format accepted by the sMAP Data Archiver.

Example of JSON object uploaded by the software:

    {
        "/cloudfridge/100002/ambient_temperature":{
            "Readings":[[1381781174000, 23.41]],
            "uuid":"1845787b-678a-4379-ad96-b61d5e834325"
        },
        "/cloudfridge/100002/compressor_power":{
            "Readings":[[1381781174000,0.00]],
            "uuid":"ce5e5fa6-cb00-486d-9d91-e2726872c519"
        },
        "/cloudfridge/100002/door_counter":{
            "Readings":[[1381781174000,1]],
            "uuid":"6714498f-7474-4064-b362-4a776186a568"
        },
        "/cloudfridge/100002/cabin_temperature":{
            "Readings":[[1381781174000,3.84]],
            "uuid":"788d6e42-2341-4e76-bed7-777e0ab9307a"
        },
        "/cloudfridge/100002/ambient_humidity":{
            "Readings":[[1381781174000,23.79]],
            "uuid":"f41f9d5d-c733-4472-b6e8-19c9e45d4662"
        },
        "/cloudfridge/100002/cabin_humidity":{
            "Readings":[[1381781174000,72.47]],
            "uuid":"085d6230-fc2a-415a-98dc-72c8f0353551"
        },
        "/cloudfridge/100002/fan_power":{
            "Readings":[[1381781174000,173.00]],
            "uuid":"17f1bdc0-9dac-4ee7-a8a0-bcd5ce0efd79"
        },
        "/cloudfridge/100002/fan_relay":{
            "Readings":[[1381781174000,1]],
            "uuid":"a148d069-a87a-4af8-846e-472a9b8dac4a"
        },
        "/cloudfridge/100002/compressor_relay":{
            "Readings":[[1381781174000,0]],
            "uuid":"ae833e4a-3bb0-47ac-b125-b66d94105cdd"
        }
    }