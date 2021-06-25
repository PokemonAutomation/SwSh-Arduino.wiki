# **WIKI UNDER CONSTRUCTION**

***

# Hardware - Teensy 2.0 and Teensy++ 2.0

This section covers the required hardware for users who have chosen Teensy 2.0 or Teensy++ 2.0.

There are 2 levels of hardware setups here. How far you get into this tutorial will depend on which level you wish to achieve.

1. **Basic Programs:** No computer control. No feedback. ([Basic Hardware](#basic-hardware) only)
2. **Advanced Programs:** Computer control. Feedback optional. ([Basic Hardware](#basic-hardware) + [Advanced Hardware](#advanced-hardware))

# Basic Hardware:

**At a minimum, you will need to buy the following components:**

1. Teensy Board (**Choose one**)
   1. [Teensy 2.0](https://www.pjrc.com/store/teensy.html) 
      1. Sufficient for the programs in this project
   2. [Teensy++ 2.0](https://www.pjrc.com/store/teensypp.html) 
      1. More powerful and expensive than the Teensy 2.0

2. Mini-USB male to USB-A male cable or adapter. (~~[example 0](https://www.amazon.com/Cmple-Pack-Male-5-Pin-Adapter/dp/B00A1PH0ZW)~~, [example 1](https://www.amazon.com/gp/product/B07QJTX59H/))

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/teensy2.jpg" height="100"> <img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/usb-a-to-usb-mini.jpg" height="100">

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/teensypp2.jpg" height="100"> <img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/usb-a-to-usb-mini.jpg" height="100">


The basic Teensy hardware setup will look something like this:

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/teensy-basic.jpg" height="350">

**Switch Lite users will also need:**

1. A USB hub or portable dock. ([example](https://www.amazon.com/gp/product/B07JK9DFKH))

> The Switch Lite does not have a USB-A port. Therefore you need either an adapter or a hub to connect the Teensy. A charging hub or dock is required to simultaneously charge and use the Teensy.
> 
> Portable docks will work for the Switch Lite. It will just not be able to output video over the HDMI.

**Optional Hardware:**

* If you will be using the [FastCodeEntry](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Basic:-FastCodeEntry) program or if you are a heavy user in general, then it is strongly recommended to get a USB-A male-to-female cable with a power switch on it. ([example](https://www.amazon.com/gp/product/B07T9BRNHW))

* If you intend to change programs very often and will be running the Switch next to a computer, then you will want a USB switch. ([example](https://www.amazon.com/gp/product/B006Z0Q2SI)) These are like USB-only KVM switches. In fact a regular KVM switch will also work. With this, you no longer have to constantly plug/unplug USBs which will eventually wear them down.

### YOU ARE DONE WITH BASIC HARDWARE; RETURN TO THE BASIC HARDWARE TUTORIAL [HERE](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Tutorial:-Windows_Teensy)

***

# Advanced Hardware:

To use any of the serial or feedback programs, you will need additional hardware.

**Buy the following additional components:**
1. Serial Board (**Pick one**)
   1. UART Cable ([CP210x controller](https://www.adafruit.com/product/954))
      > ***Avoid the Prolifice (PLxxxx) controllers. Many of them are knock-offs that do not work.***
      >  The Adafruit UART cable is reliable and beginner-friendly, but it is also quite expensive.
   2. CP210x board ([4 for $8](https://www.amazon.com/gp/product/B07T1XR9FT)) | ([2 for $8](https://www.amazon.com/gp/product/B07D6LLX19/)) | ([1 for $8](https://www.amazon.com/dp/B072K3Z3TL))
      >  If you are experienced (or confident), these are some cheaper alternatives which also work. These may require a trivial amount of extra wiring.
2. Board Connection (**Pick one**)
   1. Mini-Grabber to Male jumper wires ([example](https://www.amazon.com/gp/product/B08M5GNY47))
       > Easiest option, but item is hard to find
   2. Solderless Hammer Headers ([example](https://www.adafruit.com/product/3662))
       > Fairly easy to install. Ensure you are getting _hammer headers_, they will have a bulge on the short side to hold the pins in place
   3. Hammer Headers ([example](https://www.adafruit.com/product/2822))
       > Most difficult option! You will **need** to solder with this option. Please only pick it if you are comfortable soldering.
3. Video capture card ([example](https://www.amazon.com/gp/product/B08FC3JCL5))
4. HDMI cable(s)

***Important:** You will need a fairly powerful computer to handle serial programs with video feedback. For a single Switch with video feedback, we recommend a quad core computer no older than 2015. If you want to run 4 Switches all with feedback, we recommend a modern 8-core computer. The computer must also be running 64-bit Windows, though plan to extend support to other operating systems in the future.*

> There are many ways to set this up with varying cost and difficulty. Here we will present some simple options that do not require soldering. If you are experienced with electronics, feel free to do your own thing.

> It is worth noting that the most difficult part of the serial setup is connecting to the holes on the Teensy.
This can be made much easier by purchasing a Teensy with pins, but this is not recommended unless you plan on keeping the Teensy in a breadboard as it is too easy to damage or short the pins.

***

# Hardware Assembly: 

Here are the two options covered in this tutorial:
- [**Option 1:** UART Cable + Mini-Grabber Cables](#option-1-uart-cable--mini-grabber-cables)
- [**Option 2:** UART Cable + Solderless Hammer Headers](#option-2-uart-cable--solderless-hammer-headers)
## Option 1: UART Cable + Mini-Grabber Cables

This option is the easiest to setup, however the mini grabber cables that are needed are rarely in stock.

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/serial-teensy2-mg.jpg" height="300"> <img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/serial-teensypp2-mg.jpg" height="300">

**Required Hardware:**
1. Everything from the [previous section](#basic-hardware).
2. A [USB-to-TTL UART cable or board](https://www.adafruit.com/product/954). It is recommended to get one with the CP210x controller. ***Avoid the Prolific (PLxxxx) controllers. Many of them are knock-offs that do not work.***
3. [Mini grabber to jumper wires (male).](https://www.amazon.com/gp/product/B08M5GNY47) You want the one with ***male*** jumper wires.

<img src="https://github.com/PokemonAutomation/SwSh-Arduino/raw/master/Documentation/Tutorials/images/uart-adafruit.jpg" height="200"> <img src="https://github.com/PokemonAutomation/SwSh-Arduino/raw/master/Documentation/Tutorials/images/mini-grabber.jpg" height="200">

**Hardware Setup:**

Once you have your hardware, you need to make some connections. These are the same for both Teensy 2.0 and Teensy++ 2.0, but the locations of the holes are different. Refer to the images.

Make the following connections:
- UART cable green (TX) to Teensy D2 (RX)
- UART cable white (RX) to Teensy D3 (TX)
- UART cable black (GND) to Teensy GND (any one is fine)
- UART cable red (VCC) – leave unconnected

Note that the mini grabber clips may not fit through the holes on the Teensy. This is fine.

**Teensy 2.0:** (click on images to enlarge)

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/serial-teensy2-mg-0.jpg" height="200"> <img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/teensy2-mg-1.jpg" height="200">

**Teensy++ 2.0:** (click on images to enlarge)

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/serial-teensypp2-mg-0.jpg" height="200"> <img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/teensypp2-mg-1.jpg" height="200">

## Option 2: UART Cable + Solderless Hammer Headers

This option is cleaner, but is more involved.

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/teensy2-hammer-0.jpg" height="300"> <img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/teensypp2-hammer-0.jpg" height="300">

**Required Hardware:**
1. Everything from the [previous section](#basic-hardware).
2. A [USB-to-TTL UART cable or board](https://www.adafruit.com/product/954). It is recommended to get one with the CP210x controller. ***Avoid the Prolific (PLxxxx) controllers. Many of them are knock-offs that do not work.***
3. [Solderless Hammer Headers](https://www.adafruit.com/product/3662)
4. A box cutter or a wire cutter.
5. Pliers. (you will likely need two of them)

<img src="https://github.com/PokemonAutomation/SwSh-Arduino/raw/master/Documentation/Tutorials/images/uart-adafruit.jpg" height="200"> <img src="https://github.com/PokemonAutomation/SwSh-Arduino/raw/master/Documentation/Tutorials/images/hammer-headers.jpg" height="200">

**Hardware Setup:**

1. Use your box cutter or wire cutter to cut out 2 pairs of pins from the strip of solderless headers. ***Be very careful not to cut yourself.***
2. Insert a pair of hammer headers into the D2 and D3 holes on the Teensy.
3. Insert a hammer header into the GND hole on the Teensy. (Since you can't easily split the pair of pins, you can do GND and the pin adjacent to it.)

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/teensy-hammers-0.jpg" height="200"> <img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/teensy-hammers-1.jpg" height="200">

On Teensy 2.0, you need a LOT of force to push the hammer headers into the holes. Recommend using pliers to pull the pins out of the plastic holds and inserting the long side into the Teensy. Then put the covers back on and use pliers to squeeze it in.

Now that the pins are setup, you can make the connections. These are the same for both Teensy 2.0 and Teensy++ 2.0, but the locations of the holes are different. Refer to the images.

You will need to make the following connections:
- UART cable green (TX) to Teensy D2 (RX)
- UART cable white (RX) to Teensy D3 (TX)
- UART cable black (GND) to Teensy GND (any one is fine)
- UART cable red (VCC) – leave unconnected

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/teensy2-hammer-1.jpg" height="200"> <img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/teensypp2-hammer-1.jpg" height="200">