Boards based on the ATmega32U4 can support up to 5 finger tracking and has builtin USB support.
It can be powered through the USB connector or alternatively though the RAW/GND pins.

# Boards

The Pro Micro exists in 2 variants:

Variant   | Compatibility
----------|--------------
3.3V/8Mhz | Compatible
5V/16Mhz  | Compatible

# Pin Configuration

Connection     | Pin | USB | Pin | Connection
---------------|-----|-----|-----|-----------
 .             | TXO |     | RAW | Battery +
 .             | RXI |     | GND | Battery -
 .             | GND |     | RST | .
 GND           | GND |     | VCC | VCC
 SDA           |  2  |     | A3  | Ring finger
 SCL           |  3  |     | A2  | Thumb
 Little finger |  4  |     | A1  | Middle finger
 .             |  5  |     | A0  | Index finger
 .             |  6  |     | 15  | .
 .             |  7  |     | 14  | .
 .             |  8  |     | 16  | .
 .             |  9  |     | 10  | .

# Communication Options

* USB, using StandardFirmata
* Bluetooth, using altered StandardFirmata. Firmata needs to use Serial1 instead of Serial. See Setup() function.
If the baudrate of the HC-05 has not been changed, make sure Firmata.begin(57600) is changed to Firmata.begin(9600) in the setup() function of StandardFirmata. To change the baudrate, see https://github.com/rwaldron/johnny-five/wiki/Getting-Started-with-Johnny-Five-and-HC-05-Bluetooth-Serial-Port-Module. If your HC-05 does not have a key pin, but has a button, hold this button while connecting the +5V pin to get the device in AT mode.

# Arduino IDE

You can use the standard Sparkfun Pro Micro profile from the Arduino AVR Boards package.
