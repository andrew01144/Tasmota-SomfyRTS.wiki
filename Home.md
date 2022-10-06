# Support for CC1101

Somfy RTS transmits at 433.42MHz, compared to the more usual 433.92MHz. You can use a module that transmits at 433.92MHz, but the range will be limited to a few meters. For a real solution, you will want a 433.42MHz transmitter. This could be the popular FS1000A with the Crystal/SAW changed, or the CC1101 which is software programmable.

For those who do not want to modify an FS1000A, ```RFtxSMFY_CC1101.be``` is able to configure the CC1101 to transmit at the Somfy frequency 433.42MHz.

Edit ```RFtxSMFY_CC1101.be```: change line ```var hasCC1101 = 1```.

The CC1101 uses an SPI interface. Ensure the pin definitions in ```RFtxSMFY_CC1101.be``` are correct for your ESP32 module, and your wiring to the CC1101.

By default, the CC1101 will be configured to the Somfy frequency 433.42MHz. It can be useful to use the more standard 433.92MHz to work with other receivers. This can be set using the command ```RFtxSMFY {"UseSomfyFreq":0}```. To switch back to 433.42MHz use ```RFtxSMFY {"UseSomfyFreq":1}```,  or simply reboot the ESP32.


