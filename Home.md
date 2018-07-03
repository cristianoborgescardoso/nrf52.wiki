## Some supporting material:

###Setup Configuration:
Windows
Cygwin Dependency for libxml http://anythingsimple.blogspot.com/2010/04/install-lxml-on-cygwin.html:
`libxml2, libxml2-devel, libxslt, libxslt-devel, python-libxml2, python-libxslt`

### Tutoriais:

https://learn.adafruit.com/reverse-engineering-a-bluetooth-low-energy-light-bulb/sniff-protocol

https://learn.adafruit.com/reverse-engineering-a-bluetooth-low-energy-light-bulb/inside-the-bulb

https://learn.adafruit.com/reverse-engineering-a-bluetooth-low-energy-light-bulb/control-with-bluez

http://blog.kevindoran.co/bluetooth-programming-with-python-3/

http://electronut.in/bluey-beacon/

**UART/Serial Port Emulation over BLE**:

http://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.sdk5.v11.0.0%2Fuart_example.html&cp=4_0_0_4_4_32

**Tutorials about GPIO**:

https://devzone.nordicsemi.com/f/nordic-q-a/19242/configuration-of-digital-input-output-pins-on-nrf52

https://devzone.nordicsemi.com/tutorials/b/software-development-kit/posts/board-support-package-bsp

**Log Library**:

https://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.sdk5.v12.2.0%2Fnrf_log.html&cp=4_0_1_3_17

**Serial Like**:

https://devzone.nordicsemi.com/tutorials/b/getting-started/posts/debugging-with-real-time-terminal

### Pin Specification
Recommended usage: Low drive, low frequency I/O only.


| Pin           | GPIO        |
| ------------- |-------------|
| 27      | P0.22 |
| 28      | P0.23 |
| 29      | P0.24 |
| 37      | P0.25 |
| 38      | P0.26 |
| 39      | P0.27 |
| 40      | P0.28 |
| 41      | P0.29 |
| 42      | P0.30 |
| 43      | P0.31 |


```C
//pca10040.h
// Arduino board mappings
#define ARDUINO_SCL_PIN             27    // SCL signal pin
#define ARDUINO_SDA_PIN             26    // SDA signal pin
#define ARDUINO_AREF_PIN            2     // Aref pin
#define ARDUINO_13_PIN              25    // Digital pin 13
#define ARDUINO_12_PIN              24    // Digital pin 12
#define ARDUINO_11_PIN              23    // Digital pin 11
#define ARDUINO_10_PIN              22    // Digital pin 10
#define ARDUINO_9_PIN               20    // Digital pin 9
#define ARDUINO_8_PIN               19    // Digital pin 8

#define ARDUINO_7_PIN               18    // Digital pin 7
#define ARDUINO_6_PIN               17    // Digital pin 6
#define ARDUINO_5_PIN               16    // Digital pin 5
#define ARDUINO_4_PIN               15    // Digital pin 4
#define ARDUINO_3_PIN               14    // Digital pin 3
#define ARDUINO_2_PIN               13    // Digital pin 2
#define ARDUINO_1_PIN               12    // Digital pin 1
#define ARDUINO_0_PIN               11    // Digital pin 0

#define ARDUINO_A0_PIN              3     // Analog channel 0
#define ARDUINO_A1_PIN              4     // Analog channel 1
#define ARDUINO_A2_PIN              28    // Analog channel 2
#define ARDUINO_A3_PIN              29    // Analog channel 3
#define ARDUINO_A4_PIN              30    // Analog channel 4
#define ARDUINO_A5_PIN              31    // Analog channel 5
```
