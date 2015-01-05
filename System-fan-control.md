The system fan is quite noisy and only needed when temperature is above a certain value. The improved firmware can use the cold junction sensor to turn the fan on and off. 

![System fan mod with BC547B transistor](https://cloud.githubusercontent.com/assets/1470389/5599540/2645ce74-92c9-11e4-99b9-a71d353df677.jpg)

This utilizes the (previously unused) `ADO` testpoint that is connected to `GPIO0.25` to drive a N-channel mosfet or NPN transistor to control the fan.

The pin closest to the edge of the board is `VDC`, the other pin is `GND`.

## FET

For example: 2N7000 (N-channel mosfet).

Gate connects directly to `ADO` testpoint, source to `GND`, connect drain to former `GND` wire from fan.

## NPN transistor
For example `BC547B` (bipolar NPN transistor).

Connect `ADO` with a 4k7 resistor to BC547 `base` pin. Break the ground lead and connect it to `collector`. Connect the emitter to `GND`.

Example of this mod in picture above.