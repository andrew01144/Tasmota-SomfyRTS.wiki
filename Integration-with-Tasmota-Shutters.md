

```
    SetOption80 1
    # Configure relay1 and relay2 - this seems to be required
    ShutterRelay1 1     # optional/implied
    ShutterMode1 1      # mode 1: relay1 = up, relay2 = down.

    mosquitto_pub -t cmnd/esp32-dev-01/ShutterOpen -m ''
    mosquitto_pub -t cmnd/esp32-dev-01/ShutterPosition -m 50
    mosquitto_pub -t cmnd/esp32-dev-01/ShutterClose -m ''

    # Configure relay3 and relay4
    ShutterRelay2 3     # Shutter2 will use relay 3 and 4, required
    ShutterMode2 1
```


This implements rules similar to https://github.com/GitHobi/Tasmota/wiki/Somfy-RTS-support-with-Tasmota#using-rules-to-control-blinds

Tasmota Shutter1 (in ShutterMode 1) uses relay1 for up and relay2 for down.
When relay1 turns on, we need to send a Somfy up command.
When relay2 turns on, we need to send a Somfy down command.
When relay1 or relay2 turn off, we might need to send a Somfy stop command, but only if we think the shutter is currently moving.
If we send a 'Stop' when the shutter is stopped, the Somfy will interpret it as a 'Go-My' command.
So, don't send a 'Stop' if the shutter position is 0% or 100%.
This requires that the shutter has been reasonably calibrated, eg: ```ShutterOpenDuration1 9.5``` ```ShutterCloseDuration1 8.5```.

