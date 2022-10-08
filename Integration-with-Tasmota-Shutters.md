
This documentation is very much work in progress.

Ensure tasmotaShutterIntegration is enabled in RFtxSMFY_CC1101.be.
```
var tasmotaShutterIntegration = 1   # Create rules to make Tasmota Shutters generate Somfy commands.
```
tasmota32-ir.bin does not include support for Shutters, so build a custom Tasmota binary that includes both IR and Shutters.
> Go to the excellent [TasmoCompiler](https://gitpod.io/#https://github.com/benzino77/tasmocompiler)<br>
> Select features: ```ESP32: Generic```, Add: ```IR Support``` _(Shutters is included by default)_.<br>
> Custom parameters: ```#define CODE_IMAGE_STR "custom-ir"```<br>
> Download firmware.bin

For each of the Blinds/Shutters, you need to configure two relays to unused GPIOs. In the Tasmota WebUI, go to Configuration > Configure Module, and set something like this:

![image](https://user-images.githubusercontent.com/18399286/194704956-8ba6e670-f78d-4bf7-aa54-30386042d936.png)

Then run these commands:
```
SetOption80 1       # Enable Shutter mode.

ShutterRelay1 1     # Shutter1 will use relay1 and relay2.
ShutterMode1 1      # Mode 1: relay1 = up, relay2 = down.

# These commands should operate Shutter1
ShutterOpen1
ShutterPosition1 50
ShutterClose1

ShutterRelay2 3     # Shutter2 will use relay 3 and relay4.
ShutterMode2 1      # Mode 1: relay3 = up, relay4 = down.
```

You should now calibrate the shutter. At minimum, set the open and close times in seconds.
```
ShutterOpenDuration1 9.5
ShutterCloseDuration1 8.5
```

To do the job properly, consult the calibration instructions and videos [here](https://tasmota.github.io/docs/Blinds-and-Shutters/#button-control).

## How it works
This uses the method described [here](https://github.com/GitHobi/Tasmota/wiki/Somfy-RTS-support-with-Tasmota#using-rules-to-control-blinds), except that the rules are implemented in Berry rather than Tasmota rules.

Tasmota Shutter1 (in ShutterMode 1) uses relay1 for up and relay2 for down.
When relay1 turns on, we need to send a Somfy up command.
When relay2 turns on, we need to send a Somfy down command.
When relay1 or relay2 turn off, we might need to send a Somfy stop command, but only if we think the shutter is currently moving.
If we send a 'Stop' when the shutter is stopped, the Somfy will interpret it as a 'Go-My' command.
So, don't send a 'Stop' if the shutter position is 0% or 100%.
This requires that the shutter has been reasonably calibrated, eg: ```ShutterOpenDuration1 9.5``` ```ShutterCloseDuration1 8.5```.

