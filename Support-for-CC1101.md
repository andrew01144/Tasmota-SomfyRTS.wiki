# Support for CC1101

This documentation is very much work in progress.

## Background

Somfy RTS transmits at 433.42MHz, compared to the more usual 433.92MHz. You can use a module that transmits at 433.92MHz, but the range will be limited to a few meters. For a proper solution, you will need a 433.42MHz transmitter. You could use the popular FS1000A and change the Crystal/SAW to 433.42MHz, or the CC1101 which has a software programmable frequency.

## Using a CC1101

Edit ```RFtxSMFY_CC1101.be```: change line ```var hasCC1101 = 1``` to enable CC1101 support.

The CC1101 is configured via an SPI interface which needs to be wired to the ESP32. Choose the GPIO pins you want to use for this. I do not use the ESP32's SPI interface; I simply bit-bang GPIO pins to implement the SPI protocol, so you can choose pretty much any pins that are convenient. Using the Tasmota WebUI, choose Configuration > Configure Module, and define the SPI and IRsend pins.

_The Relay GPIOs are optional, and are defined for integration with the Tasmota Shutter and Blinds functionality. They are not wired to anything._

For example:

![image](https://user-images.githubusercontent.com/18399286/194719453-22dfa4a0-f396-4aeb-9ece-312576d346e7.png)

Then wire these pins to the CC1101 module:

| CC1101 | ESP32    |
|--------|----------|
| 3V3    | 3V3      |
| SCK    | SPI CLK  |
| MISO   | SPI MISO |
| MOSI   | SPI MOSI |
| CSN    | SPI CS   |
| GDO0   | IRsend   |
| GDO2   | not used |
| GND    | GND      |

## Selecting a different frequency
By default, the CC1101 will be configured to the Somfy frequency 433.42MHz. For troubleshooting, it can be useful to use the more standard 433.92MHz to work with other receivers. This can be set using the command ```RFtxSMFY {"UseSomfyFreq":0}```. To switch back to 433.42MHz use ```RFtxSMFY {"UseSomfyFreq":1}```,  or simply reboot the ESP32.


