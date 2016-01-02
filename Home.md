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
2. Amplification of the 0-5V variable signal to 0-10V to drive the ballast control signal.
3. Real-time clock

### Circuit-1: Pulse-width controlled DAC
The AVR MCUs lacks voltage-controlled analog output. For this, we use the duty cycle of the PWM signal coming out of an Arduino analog pin to generate a controlled analog voltage output (0-5V). This digital-to-analog conversion is facilitated using a low-pass passive filter. You can read more about how this works and potential customization [here](http://www.allegromicro.com/en/Design-Center/Technical-Documents/Hall-Effect-Sensor-IC-Publications/Method-for-Converting-a-PWM-Output-to-an-Analog-Output-When-Using-Hall-Effect-Sensor-ICs.aspx).

### Circuit-2: Amplification
The analog voltage output of the DAC ranges from 0V to 5V. To drive the 0-10V control signal of the ballast, we need to amplify the DAC output (gain=2). The job is carried out by a non-inverting amplifier using an operational amplifier IC (LM358N).

### Circuit-3: Real-time Clock
This is a typical real-time clock circuit (wall clock time), using the DS1307 IC. There are two reasons to use it: a) avoiding reprogramming every time there is a power failure and b) avoid time drift inherent in the MCU's internal real-time clock.



