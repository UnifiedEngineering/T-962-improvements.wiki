The initial design idea of this project was to reuse as much as possible of the hardware with only an optional bare minimum modification, and that is still the case. The firmware autodetects the presence of the cold-junction compensation temperature sensor. This regulates fairly OK, but I got a bit inspired by the ESTechnical ideas (they were using the MAX31855K thermocouple interface IC) and I thought it would be nice to allow measurements on the actual boards as well so I made a small extension board that I’m going to do some tests with:

https://oshpark.com/shared_projects/exlUasRm

![Thermocouple interface board](images/bettertcifreflowed.jpg)

Component list for this board:
* U[1-4] : MAX31850K
* C[1,3,5,7] : 10nF X7R 0603 capacitors as recommended by Maxim for noise suppression on the TC wires
* C[2,4,6,8] : 100nF X7R 0603 capacitors as recommended by Maxim to reduce supply-coupled noise
* R1 : 4k7 0603 1-wire pullup resistor (if not already present on the controller board it can be mounted here)

![Thermocouple interface board](images/bettertcifhookup.jpg)

![Thermocouple interface board](images/bettertcifhookup2.jpg)

![Thermocouple interface board](images/bettertciftestsetup.jpg)

It’s not the MAX31855K I’m using but the MAX31850K (4 of them). I figured I can use two channels for the existing thermocouples and two that can be attached to boards and then see how much the temperatures differ (selecting which combination of sensors that will be used for feedback might be handy). The MAX31850K utilizes a 1-wire interface as well which makes it a lot easier to interface to the existing board. Preliminary code is already present in the firmware to deal with this.

If someone really wants to use the MAX31855K chips you will need four pins or three pins + some logic if you want to run two of them as they need their own separate chip select. It IS possible to get to four pins on the board if you don’t use the analog inputs but it’s a lot more work to do than utilizing the 850’s.