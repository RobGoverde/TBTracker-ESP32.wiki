### ESP32

The TBTracker-ESP32 software is ...you wont guess it.. build around the ESP32 chip.
The ESP32 is the heart and brains of the tracker and comes in many flavors.
It is the main computer that controls the additional hardware, and how the tracker behaves.

We use the the ESP32 not as a single chip but on a board with most the additional hardware added (mind you, not the tracker hardware but the hardware to get the chip to run in the first place) and some/all the chips pins brought out for easy soldering or plugging.

I've already mentioned there where many versions of this chip, but there are even more board versions carrying this chip.
That's why its important to use the correct pins and set them accordingly in the TBTracker firmware.

Currently this is done by changing the pin numbers in de settings tab of the code but in my form I'm currently working on a database of pre defined setup's. But more on that later...

Below you see 2 ESP32 modules and a single ESP32 chip in the middle:
If you look closely you can spot the different versions on the chip, ESP32 "S2","S3" and "D0WDQ6" 

![IMG_20260405_080156899_1](https://github.com/user-attachments/assets/ec8aa3dd-eb58-47af-9ce2-a83f3395eee8)

### Radio Module

Now that we have a heart and brains we also need a voice for the tracker to speak to us.
This will come in the form of a radio module.

This module will make it possible to send data over RF (radio frequency's) to the receiving ground stations.
Common radio modules are build around the Semtec SX chips. And just like the ESP32 these come in a couple of flavors and on different boards.
Currently the supported chips are the SX1262,SX1268,SX1278,SX1278,LLCC68 and RF96.
In my fork i have also added the SX1280 for 2.4GHz LoRa support.

If you're using a pre-routed PCB for your balloon project its important to check the correct pin order on your radio module.
When you're just using wires you can rout it yourself most of the time.

Some radio modules use a TCXO (Temperature Controlled (X)Crystal Oscillator) like the SX1262.
These have a much cleaner output and a very stable output frequency even with big temperature shifts. But ...there is always a but... they are more expensive.

These radio modules will need an antenna of around 170mm for the 70cm band, more on this in the "wiring" section.

Below you see an example of some radio modules.

Ra-02 module (SX1278), RFM69 (SX1278) and 2G4M12SX (SX1280, 2.4GHz)

![IMG_20260405_082537338_1](https://github.com/user-attachments/assets/94558752-8c5c-472f-84b4-9e6de68cbb1b)

### GPS Module

Okay, so now the tracker can talk to us. But what is the point of a tracker if we can not track it?
So we need to know where the tracker is and that's where the GPS module comes in.

And you can already guess, there is more than one option. Luckily these are more straight forward.
You can go with a basic GSP module like the GP-02 or an extended module that get a fix more easily and have a fix indicator (PPS) LED.
I personally prefer basic modules for flight and extended modules for ground testing.

These GPS modules will need an antenna to receive the GPS sat signals, more on this in the "wiring" section.

Below you see a strip op basic GP-02 GPS modules:

![IMG_20260405_084603809_1](https://github.com/user-attachments/assets/13730628-d091-43c8-b924-806dc4e345ea)

### Power

Now that we have the main components listed we still need one very important thing; something to power it all.
In general there are 2 options: Battery's or Solar.

The easiest one (in my opinion) is battery's. The main downsides to battery's however is weight and limited power. Once the battery's are empty and the flight is over. Where solar can go on theoretically forever.
You will also need to take the > -50degC temperature into account at the flying altitudes.
Some battery's like the Energyzer Ultimate Lithium take cold pretty well, but insulation is still recommended.

I did some flights with insulated LiPo packs but they tend to give up at around 10Km height.

For solar there are no temperature problems as far as I know of.
The downside of solar (with the panels I currently use) is that its cumbersome to work with and even when done the setup is still very fragile.
It also needs some additional components to work more reliable like a super capacitor and a 3.3V voltage monitor to prevent brownouts.

The current setup is a good compromise between power and weight.
However, you will either launch in time or brake them at some point...

![IMG_20250727_084510852](https://github.com/user-attachments/assets/c66d92de-c2d7-4166-9c94-d245485d8180)

 