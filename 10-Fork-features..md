In this fork I want to implement some own ideas for TBTracker by Roel Kroes.
Below I will describe the changes I made:

### 2.4GHz support:

2.4GHz support for faster SSDV transfer. (2.4GHz tested ok for telemetry, SSDV first test successful.) [Added to main.]
This will make it possible to use the SX1280 radio chip and use 2.4GHz LoRa.
In order to receive this you will also need a [edited](http://github.com/RobGoverde/TBTracker-RX) version of TBTracker-RX.
    
### Board Presets:
    
Preset choices instead of changing multiple settings. [Added to main.]
The repository contains a folder called "presets", here you can copy set presets for each board.
Instead of changing the code in the "Settings" tab you can load the preset file.
Chose it from line 9 in the first tab of this TBTracker fork.

The goal is to make a growing database of files containing a ready to use setup that can easily be loaded. 

### Remote burst:

Remote controlled burst through a LoRa command. (Not yet implemented, branch made.)
The goal of this feature is to make it possible to send a remote burst command over LoRa with a simple code word protection.
There was already a "Receive" function in TBTracker that I tweaked a bit to have a code word protection and a pin that goes high after a burst command.

For the sending of a burst signal I made a simple [code](http://github.com/RobGoverde/TBTracker-ESP32-Burst-Controller) that can be used on a Heltec V3 433MHz.

This feature is still very much experimental and in progress.