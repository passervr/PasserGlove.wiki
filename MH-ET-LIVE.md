The MH-ET LIVE is an ESP32 board can support up to 5 finger tracking and has builtin USB and Wifi support.
It can be powered through the USB connector.

# Variants

An pin-compatible alternative to the MH-ET Live is the TTGO ESP32 Mini. In addition to the MH-ET Live it provide a JST-GH type battery connection and on/off switch.

# Pin Configuration

Connection | Pin  | Connection     | Pin  | . | Pin  | Connection   | Pin  | Connection
-----------|------|----------------|------|---|------|--------------|------|-----------
 .         | GND  | .              | TXD  |   | RST  | .            | GND  | .
 .         | IO27 | .              | RXD  |   | SVP  | Index finger | NC   | .
 .         | IO25 | SCL            | IO22 |   | IO26 | .            | SVN  | Thumb
 .         | IO32 | SDA            | IO21 |   | IO18 | .            | IO35 | Middle finger
 .         | TDI  | .              | IO17 |   | IO19 | .            | IO33 | Ring finger
 .         | IO4  | .              | IO16 |   | IO23 | .            | IO34 | Little finger
 .         | IO0  | GND            | GND  |   | IO5  | .            | TMS  | .
 .         | IO2  | .              | VCC  |   | 3.3V | VCC          | NC   | .
 .         | SD1  | .              | TD0  |   | TCK  | .            | SD2  | .
 .         | CLK  | .              | SD0  |   | SD3  | .            | CMD  | .

# Communication Options

* USB, using [ESP32Firmata](https://github.com/passervr/ESP32FirmataWifi) (work in progress)
* Wifi, using [ESP32FirmataWifi](https://github.com/passervr/ESP32FirmataWifi) (work in progress)

# Arduino IDE

You can use the ESP32 Dev Module profile from the ESP32 Boards package.
