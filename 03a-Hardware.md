### ESP32

The TBTracker-ESP32 software is ...you wont guess it.. build around the ESP32 chip.
The ESP32 is the heart of the tracker and comes in many flavors.
It is the main computer that controls the additional hardware, and how the tracker behaves.

We use the the ESP32 not as a single chip but on a board with most the additional hardware added (mind you, not the tracker hardware but the hardware to get the chip to run in the first place) and some/all the chips pins brought out for easy soldering or plugging.

I've already mentioned there where many versions of this chip, but there are even more board versions carrying this chip.
That's why its important to use the correct pins and set them accordingly in the TBTracker firmware.

Currently this is done by changing the pin numbers in de settings tab of the code but in my form I'm currently working on a database of pre defined setup's. But more on that later...

Below you see 2 ESP32 modules and a single ESP32 chip in the middle:
If you look closely you can spot the different versions on the chip, ESP32 "S2","S3" and "D0WDQ6" 

![IMG_20260405_080156899_1](https://github.com/user-attachments/assets/ec8aa3dd-eb58-47af-9ce2-a83f3395eee8)

