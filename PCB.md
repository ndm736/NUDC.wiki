I have purchased a [Teensy 4.0](https://www.pjrc.com/store/teensy40.html) and [single motor drivers](https://www.pololu.com/product/2960) and [5V regulators](https://www.pololu.com/product/2843) to act as the brain of your robot. To wire it all together, I have designed a printed circuit board (PCB) to hold everything together, but the inter-chip connections have not been made. So you can use the PCB for other microcontrollers, motor drivers, and regulators, but at the price of having to make all the connections yourself with solder.

Here is the full circuit diagram:

![insert diagram](https://github.com/ndm736/NUDC/blob/main/img/circuit_diagram.png)


which is a lot more useful than an image of the board:

![see the sample board](https://github.com/ndm736/NUDC/tree/main/img)


Here is the pinout of the Teensy 4.0:

![](https://github.com/ndm736/NUDC/blob/main/img/teensy4-card-front.png)


![](https://github.com/ndm736/NUDC/blob/main/img/teensy4-card-back.png)


Note that the Teensy gets power from the USB cable and the Vin pin, which can be bad if the battery is on while the USB cable is plugged in, so cut the tiny trace on the bottom of the board so that the Teensy is only powered by the battery (I'll do this for you if you don't have your board yet).

It also helps to have a little breakout board for the motors to plug into:

![see the sample robot](https://github.com/ndm736/NUDC/tree/main/img)

