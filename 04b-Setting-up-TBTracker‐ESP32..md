#Setup.h vs Presets
In the original TBTracker-ESP32 firmware setting up the tracker is done in the Settings.h tab.
The fork I made works with presets, this is different from the original firmware and will be discussed in chapter 10 (Fork Features later on).
The following focuses on the original firmware.

# Opening the code
Navigate to the TBTracker-ESP32 folder and double click on the file "TBTracker-ESP32.ino".
If all previous steps were successful this will open Arduino IDE together with a lot of other tabs.

# Changing the settings
Now its time for a very important step en that is setting up your tracker settings.
Here we will define the pins we wired earlier and also the mode we want to use, our callsign and much more.
I will go over the different settings as we encounter them scrolling down.

## Allow debug
This will show what the tracker is doing in the serial monitor, useful for debugging.
You can comment this out (that means putting two forward slashes (//) in front of it so it no longer works) if you happen to run out of space on your module.
This is not likely to happen, I leave it on all the time.

## SPI pins
Here we define the SPI pins that we discussed in the hardware section before (SCK, MOSI, MISO, CS,).

## Radio chip
Here we define the radiochip we are using (SX1278, SX1262 etc.) Uncomment (remove //) the one you use and make sure the rest is commented out.

## TCXO
Look at you radio module specs, if it has a TCXO (like the SX1262) enter 1.6, else leave it at 0.0

## Other radio pins
Here we define the other radio pins line DIO1, DIO0 etc as we discussed in the hardware section.

## Voltage divider setup
Here we setup the voltage divider. (More info to come.)

## BME280 sensor setup
Here we setup the BME280 sensor. (More info to come.)

## Calibrate
This is a special section to enter calibration mode. This will output a continuous signal that can be used together with frequency offset to compensate for radio inaccuracy. 

## GPS
Hidden in the modulation settings we find the GPS settings (currently line 336 of the code). Here we define the GPS pins.
