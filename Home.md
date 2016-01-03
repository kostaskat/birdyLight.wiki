# Welcome to the birdyLight wiki!

I have a passionate bird breader among my beloved ones. Bird behaviour (especially when it comes to reproduction) is known to be sensitive to natural light and particularly its changes throughout the day resp. seasons. So I set out to build a system that automatically controls light intensity in an indoors environment, following the sun cycle throughout the day, throughout the year. 

## High-Level Description
To emulate sunset/sunrise, the fluorescent light source is dimm-able using a voltage controlled specialized device, named **electronic dimming ballast**. You can read more about these [here](https://en.wikipedia.org/wiki/Electrical_ballast#Electronic_ballasts). Essentially, the electronic ballast is a voltage (0-10V) controlled light source, with a sensitivity of 1%. At 10V control voltage level, the source emits light at full intensity (sunshine), whereas at 0V control voltage the light source emits minimum light (moon). In case you want to fully cut light off during the night, you can use an electronically controlled fuse, but this is not implemented here. Depending on the ballast you use, you have to follow the vendor instruction to cable up the ballast to your fluorescent light lamps. Make also sure you buy a ballast that is dimm-able and which is able to drive the type of your lamp(s) (e.g. t5 or t8). I use the "_Quicktronic Intelligent Qti 2x28/54 DIM" by OSRAM_, but there is no reason why one should use the same, as long as you preserve the control line voltage (0-10V) and the ballast has dimming capability.

The ballast 0-10V line is driven by an MCU (Arduino/Atmel based). The MCU effectively maintains wall clock time (using an external real-time clock chip) and periodically executes an algorithm that drives the system through four possible states:

1. Day (control line voltage=10V)
2. Night (control line voltage=0V)
3. Sunrise (control line voltage= 10V*percentage of sunrise progress)
4. Sunset (control line voltage= 10V-10V*percentage of sunset progress)

## Circuitry
There are three types of circuits (using discrete elements/ICs on a breadboard) that are needed:

1. Digital to Analog Converter or -more precisely- duty cycle controlled analog voltage output (0-5V)
2. Amplification of the 0-5V variable signal to 0-10V to drive the ballast control signal
3. Real-time clock

### Circuit-1: Pulse-width controlled DAC
The AVR MCUs lacks voltage-controlled analog output. For this, we use the duty cycle of the PWM signal coming out of an Arduino analog pin to generate a controlled analog voltage output (0-5V). This digital-to-analog conversion is facilitated using a low-pass passive filter. You can read more about how this works and potential customization [here](http://www.allegromicro.com/en/Design-Center/Technical-Documents/Hall-Effect-Sensor-IC-Publications/Method-for-Converting-a-PWM-Output-to-an-Analog-Output-When-Using-Hall-Effect-Sensor-ICs.aspx).

### Circuit-2: Amplification
The analog voltage output of the DAC ranges from 0V to 5V. To drive the 0-10V control signal of the ballast, we need to amplify the DAC output (gain=2). The job is carried out by a non-inverting amplifier using an operational amplifier IC (LM358N).

### Circuit-3: Real-time Clock
This is a typical real-time clock circuit (wall clock time), using the DS1307 IC. There are two reasons to use it: a) avoiding reprogramming every time there is a power failure and b) avoid time drift inherent in the MCU's internal real-time clock.

## Bill of Materials

* 1x Arduino Board (Uno is used here, make sure you have the right pin capability for other Arduino types or forks)
* 1x LM358N IC
* 1x DS1307 IC
* 2x 1KΩ Resistors
* 2x 2.2KΩ Resistors
* 1x 3.3KΩ Resistors
* 1x 2.2μF Electrolytic Capacitor
* 1x 0.1uF Ceramic capacitor
* 1x 32.768 KHz, 12.5 pF crystal oscillator
* 1x 3V lithium coin cell battery (e.g. CR2032)
* 1x Coin cell battery holder
* 1x 2-pin potentiometer
* 1x 16x2 LCD Display (compatible with the Hitachi HD44780 driver)
* 1x 12V DC Power Supply
* 1x Full-sized Breadboard (Dimensions: 2.2" x 7" x 0.4" | 5.5 cm x 17 cm x 1cm)
* 1x Electronic Dimmer Ballast controlled by 0-10V DC control voltage (e.g. OSRAM Quicktronic Intelligent Qti 2x28/54 DIM)
* 2x Fluorescent Light Bulbs (Number and Type of bulbs need to be compatible with ballast used)
* 2x Long Prototyping Cables (long enough to span the distance between the breadboard and the mounting point of the light bulbs/ballast)
* 50x Prototyping breadboard jumper wires
* 1x USB-to-Mini-USB cable to program the Arduino Board

## System Diagram 
Below is the diagram of the system, showing the Arduino UNO board and its pin connectivity to the breadboard. On the breadboard, the various circuits are laid out, including the LCD display. The two control lines connecting to the control lines of the ballast are shown too: the LM358N output pin connects to the positive pin of the ballast 0-10V control line; connect a GND pin on the breadboard to the GND pin of the ballast 0-10V control line.

![](https://github.com/earthlink/birdyLight/blob/master/Birdy.png)

The same diagram with additional annotation showing the grouping of discrete elements to implementing circuits is shown below.

![](https://github.com/earthlink/birdyLight/blob/master/Birdy_Annotated.png)

## Software
For the firmware (birdy.ino) to compile, you need to have avr-libc version 1.8.1 or higher. In case you use your own cross-compilation chain, you have to make sure you satisfy this dependency.  In case you use the standard Arduino IDE, at the time of this writing the canned IDE as provided by the Arduino distribution does not come with a version of avr-libc builds v.1.8.1. So, if you are used to using the Arduino IDE, you can download and use custom builds against the 1.8.1 avr-libc, available [here](http://swfltek.com/arduino/build/index.html).

You will also need a custom library that streamlines the interfacing with the DS1307 real-time clock. You need to download the [RTCLib](https://github.com/adafruit/RTClib) and add it as a dependency within the build environment you use.

## Building and Running
Before you build and download the firmware to your MCU, you need to set values to following pre-compiler constants:

1. Coordinates of the location you are looking to follow the sun at. Specifically you need to set the constants _MY_LATITUDE_ and _MY_LONGITUDE_ to the seconds of North Latitude and seconds of East Longitude of your location respectively. For instance, to emulate sunlight in New York City, US, you would set MY_LATITUDE=40.7142 and MY_LONGITUDE=-74.0064.

2. Duration (in seconds) of sunrise resp. sunset. For sunrise, this translates to the time period it will take from the time point the sun starts coming up until it is fully visible. For sunset, it translates to the time period it will take from the time point the start starts fading until it becomes not visible. This duration is specified by assigning a value to the pre-compiler constant _SUNCHANGE_DURATION_SECONDS_

After you successfully build and download the firmware to your MCU, make sure that your deployment is powered by a DC supply of 12V. In case your RTC circuit runs out of battery, a warning sign appears on the LCD.

