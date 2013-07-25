# Stardust Specifications

Stardust is the CPU and Communication board for the Cloudfridge project. It is composed of a [Broadcom WICED](http://www.broadcom.com/products/wiced/wifi/) wireless module featuring the Broadcom BCM43362 WiFi chip and a ST STM32F20 ARM Cortex-M3 CPU.

Stardust is a "stamp" size module with a 30-pin connector that is made as a stand-alone, piggy-back board to accommodate a variety of relay and sensor boards. 

In the Cloudfridge project, while the [Redshift](https://github.com/cloudfridge/cloudfridge/wiki/Redshift-Specifications) relay and sensor board covers a variety of refrigeration equipment, we expect the need for different relay and sensor boards in the future.

## Main Features

* Single band 2.4GHZ IEEE 802.11b/g/n
* ARM 32-bit Cortex-M3 CPU @120 MHz
* 128 kB SRAM
* 1 Mbit Flash memory in the CPU
* 8 Mbit extended SPI Flash in the module
* Peripherals: SPI, I2C, I2S, GPIO, UART
* IR input sensor

The antenna is integrated in the WICED module. A 10-pin JTAG connector is used on Stardust for firmware programming. JTAG adapters used is the [Olimex ARM-USB Tiny](https://www.olimex.com/Products/ARM/JTAG/ARM-USB-TINY/) in combination with the [ARM-JTAG-20-10](https://www.olimex.com/Products/ARM/JTAG/ARM-JTAG-20-10/) cable adapter.

## Board PCB
Dimensions: 50.80 x 38.10 mm

![Board](https://raw.github.com/cloudfridge/cloudfridge/master/docs/stardust-pcb-v1-0.png)

[Download PDF](https://raw.github.com/cloudfridge/cloudfridge/master/docs/stardust-pcb-v1-0.pdf)

##Stardust Picture

![Board](https://raw.github.com/cloudfridge/cloudfridge/master/docs/Stardust.png)

## Board connector pinout
<table>
 <tr><td>
 <table>
  <tr><th>PIN</th><th>Function</th></tr>
  <tr><td>1</td><td>GND</td></tr>
  <tr><td>2</td><td>GND</td></tr>
  <tr><td>3</td><td>5V</td></tr>
  <tr><td>4</td><td>3V3</td></tr>
  <tr><td>5</td><td>RELAY4_RST</td></tr>
  <tr><td>6</td><td>LCD_DB7</td></tr>
  <tr><td>7</td><td> RELAY3_SET </td></tr>
  <tr><td>8</td><td> LCD_DB6 </td></tr>
  <tr><td>9</td><td> RELAY4_SET </td></tr>
  <tr><td>10</td><td> LCD_DB5 </td></tr>
 </table>
 </td>
 <td>
 <table>
  <tr><th>PIN</th><th>Function</th></tr>
  <tr><td>11</td><td> RELAY3_RST </td></tr>
  <tr><td>12</td><td> LCD_DB4 </td></tr>
  <tr><td>13</td><td> I2C SCL </td></tr>
  <tr><td>14</td><td> RELAY1_RST </td></tr>
  <tr><td>15</td><td>I2C SDA</td></tr>
  <tr><td>16</td><td> RELAY1_SET </td></tr>
  <tr><td>17</td><td> RELAY2_SET </td></tr>
  <tr><td>18</td><td> RELAY2_RST </td></tr>
  <tr><td>19</td><td> LCD_RS </td></tr>
  <tr><td>20</td><td> LCD_E </td></tr>
 </table>
 </td>
 <td>
 <table>
  <tr><th>PIN</th><th>Function</th></tr>
  <tr><td>21</td><td> SENSOR2 </td></tr>
  <tr><td>22</td><td> SENSOR1 </td></tr>
  <tr><td>23</td><td> SENSOR4 </td></tr>
  <tr><td>24</td><td> SENSOR3 </td></tr>
  <tr><td>25</td><td> METER_RESET </td></tr>
  <tr><td>26</td><td> METER_INT </td></tr>
  <tr><td>27</td><td> SENSOR5 </td></tr>
  <tr><td>28</td><td>USER PB2</td></tr>
  <tr><td>29</td><td> TESTMODE </td></tr>
  <tr><td>30</td><td> VBAT </td></tr>
 </table>
 </tr>
</table>