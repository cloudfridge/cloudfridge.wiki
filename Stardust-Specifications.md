# Stardust Specifications

Stardust is the CPU and Communication board for the Cloudfridge project. It is composed of a [Broadcom WICED](http://www.broadcom.com/products/wiced/wifi/) wireless module featuring the Broadcom BCM43362 WiFi chip and a ST STM32F20 CPU.

Stardust is a "stamp" size module with a 30-pin connector that is made as a stand-alone, piggy-back board to accommodate a variety of relay and sensor boards. 

In the Cloudfridge project, while the [Redshift](https://github.com/cloudfridge/cloudfridge/wiki/_new?wiki[name]=Redshift%20Specifications) relay and sensor board covers a variety of refrigeration equipment, we expect the need for different relay and sensor boards in the future.

## Main Features

* Single band 2.4GHZ IEE 802.11b/g/n
* ARM 32-bit Cortex-M3 CPU @120 MHz
* 128 kB SRAM
* 1 Mbit Flash memory in the CPU
* 8 Mbit extended SPI Flash in the module
* Peripherals: SPI, I2C, I2S, GPIO, UART
* IR input sensor

The antenna is integrated in the WICED module. A 10-pin JTAG connector is used on Stardust for firmware programming.

## Board connector pinout
_TODO_

