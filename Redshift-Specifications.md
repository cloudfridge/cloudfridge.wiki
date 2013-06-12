# Redshift Specifications

The Redshift board is the control and sensing hardware for Cloudfridge and it is used in combination with the CPU and Communication board [Stardust](https://github.com/cloudfridge/cloudfridge/wiki/Stardust-Specifications).

Redshift has the ability to control and monitor four independent electric loads, and to monitor an additional two loads. It is also used to acquire data from temperature, humidity and door opening sensors, and to accommodate for other kind of sensors for future experimentations.

## Main Features

* 2 independent, controlled and metered electric loads 24 VAC to 110 VAC, 40 A max
* 2 independent, controlled and metered electric loads 24 VAC to 110 VAC, 20 A max
* 2 metered electric loads (using split-coil CTs)
* 2 NTC thermocouple inputs
* 2 hall-effect door opening sensors inputs
* 1-Wire interface connectors
* LCD display interface 
* On-board power supply (1 A)

The Redshift board is powered by a single 110 VAC circuit. Power is provided to 4 different metered circuits that are also controlled by one of the built-in relays.
