## Setup the Hardware from Scratch

Depending on what micro-controller you bought and your OS; the setup will be slightly different.
> This tutorial assumes you _have not_ used the micro-controller below.
> 
> **If you already have set up your micro-controller, proceed to the next headline.**

| Teensy2.0 | ProMicro |
| --- | --- |
| [Windows](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Tutorial:-Windows_Teensy) | [Windows](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Tutorial:-Windows_ProMicro) |
| [Mac OS](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Tutorial:-Mac_Teensy) | [Mac OS](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Tutorial:-Mac_ArduinoProMicro) |

## Setup the Hardware for Advanced Programs

1. Setup Capture Card
   1. Connect HDMI cable (HDMI side) to Switch dock.
   2. Plug Capture Card onto other end of HDMI cable
   3. Plug Capture Card (male-USB side) into PC.
2. Setup UART Cable
   1. [Teensy Hardware Example](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Hardware-Example:-Teensy)
   2. [ProMicro Hardware Example](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Hardware-Example:-ProMicro)
3. Plug UART (USB side) into the PC
4. Plug micro-controller (Teensy or ProMicro) into a USB slot on the Switch dock.
5. Run the Serial Program package.

## Setup the Software for Advanced Programs

| Windows | Mac OS |
| --- | --- |
| [Tutorial](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Tutorial:-Windows_Serial) | _Not Supported_ |

## What do Advanced Programs do?

Adding serial connectivity between the device and a computer is the next level of automation. This allows your computer to control your device and therefore your Switch. Serial programs run on the computer with the device acting as a proxy.

Since serial programs reside on the computer, they are less limited* by the memory limitations of the device. This allows serial programs to be much more sophisticated. Furthermore, a computer can control multiple devices (and therefore Switches) simultaneously. Thus you can have multi-Switch programs.

> **For reasons involving latency, many of the "fast" programs cannot run reliably over a serial connection. These programs partially remain on the device. For this reason, PABotBase has a library of subroutines that handle these timing-sensitive operations. Unfortunately, this library is too large to fit onto the Arduino Uno R3. Therefore, the Arduino Uno R3 cannot run all the programs in our serial programs package even though the device is supposed to be just a proxy.*

Serial connectivity will allow you to run the AdvancedPrograms package which has most of the basic programs as well as the [advanced programs](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Programs:-Advanced-List).

When combined with video capture, you can play your Switch on your computer and easily fire off programs with just a few clicks.

Thus you now have tool-assisted gameplay. This can be useful for many things - such as getting into a crowded Max Raid that has a complicated raid code.

<img src="https://github.com/PokemonAutomation/SwSh-Arduino/blob/master/Documentation/Tutorials/images/serial-setup.jpg" height="400"> <img src="https://github.com/PokemonAutomation/SwSh-Arduino/blob/master/Documentation/Tutorials/images/serial-programs-0.png" height="400">

***Important:** You will need a fairly powerful computer to handle serial programs with video feedback. For a single Switch with video feedback, we recommend a quad core computer no older than 2015. If you want to run 4 Switches all with feedback, we recommend a modern 8-core computer. The computer must also be running 64-bit Windows, though plan to extend support to other operating systems in the future.*

### Full Feedback (Serial + Capture Card)

Full feedback extends serial connectivity with video recogition to produce programs that respond to and adapt to game events. At this point, the program is imitating a human player who can see the screen and hear sounds.

Full feedback enables the most powerful programs that are available. For example:
- [Automatic purple beam finding.](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Advanced:-PurpleBeamFinder)
- Autonomous shiny hunting with automatic shiny detection. (example: [Regigigas](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Advanced:-ShinyHuntAutonomous-Regigigas2))
- [AutoMaxLair](https://github.com/PokemonAutomation/AutoMaxLair) - aka automated Dynamax Adventure.

<img src="https://github.com/PokemonAutomation/SwSh-Arduino/blob/master/Documentation/SerialPrograms/images/ShinyHuntAutonomous-Regigigas2.jpg" width="800">
<img src="https://github.com/PokemonAutomation/SwSh-Arduino/blob/master/Documentation/Tutorials/images/automaxlair-prototype.jpg" height="400">

