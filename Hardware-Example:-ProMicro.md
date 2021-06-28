# ProMicro Hardware Assembly: 

Here are the two options covered in this tutorial:
- [**Option 1:** UART Cable + Mini-Grabber Cables](#option-1-uart-cable--mini-grabber-cables)
- [**Option 2:** UART Cable + Solderless Hammer Headers](#option-2-uart-cable--solderless-hammer-headers)

## Option 1: UART Cable + Mini-Grabber Cables

This option is the easiest to setup, however the mini grabber cables that are needed are rarely in stock.

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/serial-pro-micro-mg.jpg" height="400">

**Required Hardware:**
1. Everything from the [previous section](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Hardware:-ProMicro#basic-hardware).
2. A [USB-to-TTL UART cable or board](https://www.adafruit.com/product/954). It is recommended to get one with the CP210x controller.
> ***Avoid the Prolific (PLxxxx) controllers. Many of them are knock-offs that do not work.***
3. [Mini grabber to jumper wires (male).](https://www.amazon.com/gp/product/B08M5GNY47) You want the one with ***male*** jumper wires.

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/uart-adafruit.jpg" height="200"> <img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/mini-grabber.jpg" height="200">

**Hardware Setup:**

Once you have your hardware, you need to make some connections.

Make the following connections:
- UART cable green (TX) to Pro Micro RX1
- UART cable white (RX) to Pro Micro TX0
- UART cable black (GND) to Pro Micro GND (any one is fine)
- UART cable red (VCC) – leave unconnected

Note that the mini grabber clips may not fit through the holes on the Pro Micro. This is fine.

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/serial-pro-micro-mg-0.jpg" height="200"> <img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/serial-pro-micro-mg-1.jpg" height="200">

## Option 2: UART Cable + Solderless Hammer Headers

This option is cleaner, but is more involved.

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/pro-micro-hammer-0.jpg" height="400">

**Required Hardware:**
1. Everything from the [previous section](https://github.com/PokemonAutomation/SwSh-Arduino/wiki/Hardware:-ProMicro#basic-hardware).
2. A [USB-to-TTL UART cable or board](https://www.adafruit.com/product/954). It is recommended to get one with the CP210x controller.
> ***Avoid the Prolific (PLxxxx) controllers. Many of them are knock-offs that do not work.***
3. [Solderless Hammer Headers](https://www.adafruit.com/product/3662)
4. A box cutter or a wire cutter.
5. Pliers. (you will likely need two of them)

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/uart-adafruit.jpg" height="200"> <img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/hammer-headers.jpg" height="200">

**Hardware Setup:**

1. Use your box cutter or wire cutter to cut out 2 pairs of pins from the strip of solderless headers. ***Be very careful not to cut yourself.***
2. Insert a pair of hammer headers into the TX and RX holes on the Pro Micro.
3. Insert a hammer header into the GND hole on the Pro Micro. (Since you can't easily split the pair of pins, you can do GND and the pin adjacent to it.)

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/pro-micro-hammers-0.jpg" height="200"> <img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/pro-micro-hammers-1.jpg" height="200">

You will need a LOT of force to push the hammer headers into the holes. Recommend using pliers to pull the pins out of the plastic holds and inserting the long side into the Pro Micro. Then put the covers back on and use pliers to squeeze it in.

Now that the pins are setup, you can make the connections.
- UART cable green (TX) to Pro Micro RX1
- UART cable white (RX) to Pro Micro TX0
- UART cable black (GND) to Pro Micro GND (any one is fine)
- UART cable red (VCC) – leave unconnected

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/pro-micro-hammer-1.jpg" height="400">