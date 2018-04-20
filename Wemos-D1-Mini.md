The Wemos D1 Mini can support 1 finger tracking and can communicate though USB or Wifi
It can be powered through the USB connector. There are unconfirmed rumours that you can connect a Li-Ion battery to the 5V pin (https://www.reddit.com/r/arduino/comments/4i9bjz/powering_wemos_d1_mini_using_batteries/)

# Pin Configuration

Connection     | Pin | USB | Pin | Connection
---------------|-----|-----|-----|-----------
 .             | RST |     | TX  | .
 Index finger  | A0  |     | RX  | .
 .             | D0  |     | D1  | SCL
 GND           | D5  |     | D2  | SDA
 .             | D6  |     | D3  | .
 .             | D7  |     | D4  | . 
 .             | D8  |     | G   | GND
 VCC           | 3V3 |     | 5V  | .

# Communication Options

* USB, using StandardFirmata
* Wifi, using StandardFirmataWifi

# Arduino IDE

You can use the Wemos D1 R2 & Mini profile from the ESP 8266 package.