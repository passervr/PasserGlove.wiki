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

# Arduino IDE

You can use the standard Sparkfun Pro Micro profile from the Arduino AVR Boards package.
