Boards based on the ATmega328 can support up to 5 finger tracking but requires an external USB controller for communication.
It can be powered through the RAW/GND pins.

# Boards

The Arduino Pro Mini exists in 4 variants:

Variant              | Compatibility
---------------------|--------------
3.3V/8Mhz/ATmega168  | Untested
5V/16Mhz/ATmege168   | Untested
3.3V/8Mhz/ATmega328P | Untested
5V/16Mhz/ATmege328P  | Compatible

# Pin Configuration

Connection     | Pin | USB | Pin | Connection
---------------|-----|-----|-----|-----------
 .             | TXO |     | RAW | Battery +
 .             | RXI |     | GND | Battery -
 .             | RST |     | RST | .
 GND           | GND |     | VCC | VCC
 SDA           |  2  |     | A3  | Ring finger
 SCL           |  3  |     | A2  | Thumb
 .             |  4  |     | A1  | Middle finger
 .             |  5  |     | A0  | Index finger
 .             |  6  |     | 13  | .
 .             |  7  |     | 12  | .
 .             |  8  |     | 11  | .
 .             |  9  |     | 10  | .

Pin | Connection
----|-----------
A5  | SCL
A6  | SDA
A7  | Little finger
A8  |

# Communication Options

* external USB, using StandardFirmata
* bluetooth (HC-05), using StandardFirmata.
  If the baudrate of the HC-05 has not been changed, make sure Firmata.begin(57600) is changed to Firmata.begin(9600) in the setup() function of StandardFirmata. To change the baudrate, see https://github.com/rwaldron/johnny-five/wiki/Getting-Started-with-Johnny-Five-and-HC-05-Bluetooth-Serial-Port-Module. If your HC-05 does not have a key pin, but has a button, hold this button while connecting the +5V pin to get the device in AT mode.