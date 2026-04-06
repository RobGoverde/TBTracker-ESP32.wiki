Now its time to wire the components to each other. 

If your ESP32 board is already in the presets, great! 
You will have a little cheat sheet to tell you how to wire the pins.
If not you will have to figure out the correct pins yourself based on the specific board info.

You can build your own PCB (printed circuit board) to house and connect the hardware, or use separate wires to connect everything.

So what is it we will connect?

## The Radio Module
Lets start with the radio module, the voice of the tracker. This is the hardest part of the wiring but don't worry, you got this.

### SPI
SPI is the communication between the radio module and the ESP32.
It sets the radio chip up for basic functions and uses it further on to control the radio module and get status updates.
If SPI is not setup correctly you will soon be greeted with a -2 error code in the serial monitor.
More on that in the troubleshooting section.

The SPI wiring consists of 4 connections:
* SCK (Clock)
* MISO (Master In Slave Out)
* MOSI (Master Out Slave In)
* CS (Chip Select) [Same as NSS]

In short:
The SCK signal makes sure the ESP32 and the radio chip are "talking" at the same pace. The MISO line is for the radio module (Slave) to talk to the ESP32 (Master), and the MOSI pin the other way around.
The CS pin is like a poke from the master, "Hey radiomodule, i'm taling to you!".

Connect these pins as described in the preset file (lines 8-11) or as suited for your board, for example:

  `#define SCK 4`
  `#define MISO 5`
  `#define MOSI 6`
  `#define CS 7`


### Additional connections
There are some more connections on the radio module that need to be made.
These are defined on line 14 to 19.

It these are stated as -1 in the preset file there is no need to wire them. The use depends on the specific radio module and/or modulation.

These connections are:
*  PIN_NSS [This is the same as CS, you have already wired this. Bit redundant might change it later.]
*  PIN_DIO0
*  PIN_BUSY  
*  PIN_RESET
*  PIN_DIO1
*  PIN_DIO2

You will find these on the back of you radio module, wire them to the defined pins accordingly, for example:

 `#define PIN_NSS 7`
  `#define PIN_DIO0 3`
  `#define PIN_BUSY -1`
  `#define PIN_RESET 10`
  `#define PIN_DIO1 -1`
  `#define PIN_DIO2 -1`

Good job! 
That was the hardest part of the wiring.

Time to move on.

