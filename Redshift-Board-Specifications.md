# Redshift Specifications

The Redshift board is the control, power measurement and sensing hardware for Cloudfridge,it incorporates the CPU and WiFi Communication board [Stardust](https://github.com/cloudfridge/cloudfridge/wiki/Stardust-Specifications), and it is used in combination with  external sensors.

Redshift has the ability to control and monitor four independent electric loads, and to monitor an additional two loads. It is also used to acquire data from temperature, humidity and door opening sensors, and to accommodate for other kind of sensors for future experimentations.

### Downloads
-[Board Schematics](https://raw.github.com/cloudfridge/cloudfridge/master/docs/redshift-schematics.pdf)
-[Board PCB](https://raw.github.com/cloudfridge/cloudfridge/master/docs/redshift-pcb.pdf)
-[Board BOM](https://raw.github.com/cloudfridge/cloudfridge/master/docs/redshift-BOM.xls)

## Main Features

* 2 independent 40 A max, controlled and metered electric loads 24 VAC to 120 VAC 
* 2 independent 20 A max, controlled and metered electric loads 24 VAC to 120 VAC
* 2 additional meters for electric loads (split-coil CT)
* 2 NTC thermocouple inputs
* 2 hall-effect door opening sensor inputs
* 1-Wire sensors interface
* 1 Parallel LCD display interface 
* On-board power supply (1 A)
* 30-pin Stardust connector

The Redshift board is connected to the mains, and it is powered by a single 110 VAC circuit.

### Power and Meters

Power is provided to 4 independent metered circuits that are also controlled by the on-board relays. Current is measured on these 4 circuits by a hall-effect current sensor, built into the board. These 4 circuits are meant to be the power source for all the refrigeration system components: compressor and condensing unit, evaporator fan, defrost unit, and for an additional compressor or another electric load.

The two additional power meters can be used to acquire total power consumption of the system to take in account of lights or other power usage that is not metered individually, or to acquire power usage of other electric loads external to the refrigeration system.

### Sensors

Two thermocouple NTP sensors can be connected directly into the board. Other digital temperature and humidity sensors, such as the Visible Energy TH-Sensor and T-Sensor, are connected to the [1-Wire interface](http://www.maximintegrated.com/app-notes/index.mvp/id/1796). The 1-Wire bus can be used for connecting many daisy-chained sensors, even to distances more than 20m.

Two door opening sensors are connected when available, to the GPIO inputs of the board.

### Block Diagram
![Diagram](https://raw.github.com/cloudfridge/cloudfridge/master/docs/redshift-block-diagram.png)

### Board PCB
![Picture](https://raw.github.com/cloudfridge/cloudfridge/master/docs/redshift-pcb-v1-0.png)

### Redshift Picture
![Picture](https://raw.github.com/cloudfridge/cloudfridge/master/docs//Redshift.jpg)