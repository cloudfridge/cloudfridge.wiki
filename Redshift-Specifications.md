# Redshift Specifications

The Redshift board is the control, power measurement and sensing hardware for Cloudfridge, and it is used in combination with the CPU and WiFi Communication board [Stardust](https://github.com/cloudfridge/cloudfridge/wiki/Stardust-Specifications).

Redshift has the ability to control and monitor four independent electric loads, and to monitor an additional two loads. It is also used to acquire data from temperature, humidity and door opening sensors, and to accommodate for other kind of sensors for future experimentations.

## Main Features

* 2 independent, controlled and metered electric loads 24 VAC to 110 VAC, 40 A max
* 2 independent, controlled and metered electric loads 24 VAC to 110 VAC, 20 A max
* 2 metered electric loads (using split-coil CTs)
* 2 NTC thermocouple inputs
* 2 hall-effect door opening sensors inputs
* 1-Wire interface connectors
* 1 Parallel LCD display interface 
* On-board power supply (1 A)

The Redshift board is powered by a single 110 VAC circuit. 

### Power and Meters

Power is provided to 4 independent metered circuits that are also controlled by one of the on-board relays. Current is measured on these 4 circuits by a hall-effect current sensor, built into the board. These 4 circuits are meant to provide power to the refrigeration system components: compressor and condensing unit, evaporator fan, defrost unit, and for an additional compressor or other component.

The two additional power meters can be used to acquire total power consumption of the system to take in account of lights or other power usage that is not metered individually, or to acquire power usage of other systems external to the refrigeration unit.

### Sensors

Two thermocouple NTP sensors can be connected directly into the board. Other digital temperature and humidity sensors, such as the Visible Energy TH-Sensor or T-Sensor, are connected to the [1-Wire interface](http://www.maximintegrated.com/app-notes/index.mvp/id/1796). The 1-Wire bus can be used for connecting many daisy-chained sensors, even to distances larger than 20m.

Two door opening sensors are connected if available, to the I/O inputs on the board.

### Board PCB
_TODO_
