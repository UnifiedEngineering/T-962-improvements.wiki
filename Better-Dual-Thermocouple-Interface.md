Dual MAX31850K Thermocouple Interface Board

Here's a low cost, easy to install, dual thermocouple interface. It is used to replace a poorly designed thermocouple interface on oven's controller board. This custom interface uses two Analog Devices/MAXIM integrated circuits, part number: MAX31850KATB+.  These IC's provide more accurate temperatures and include Cold Junction compensation. The T-962 Cold Junction Mod, using the Dallas 18B20, is not necessary after implementing this interface.

<img width="759" height="630" alt="image" src="https://github.com/user-attachments/assets/001befee-b92a-40e6-b905-2fc4ed648e23" />

Here's the interface board fully installed on the T-962 controller board.

<img width="754" height="827" alt="image" src="https://github.com/user-attachments/assets/65c5479e-4315-436b-97e6-8939854acb71" />


The Gerber and Stencil files are available for download below.  I purchased my board from OSH Park, in quantity of 3, shipped (USPS Ground Advantage) for a cost of $7.20 USD.

[GerbersZipped.zip](https://github.com/user-attachments/files/28287578/GerbersZipped.zip)


Here's a render of the top and bottom

<img width="386" height="691" alt="PCB_TopRender" src="https://github.com/user-attachments/assets/4b42fa91-f78a-4dba-a9de-aa301d3a88a0" />

<img width="386" height="689" alt="PCB_BottomRender" src="https://github.com/user-attachments/assets/09f26f61-1241-4815-a0ca-a60dbce49559" />



List Of Materials


<img width="532" height="390" alt="image" src="https://github.com/user-attachments/assets/4ee65a4d-0172-4b57-8bd4-fc3d98b95d15" />


Sourcing Parts - I bought most of the parts from AliExpress.com to save on costs.  For the chips, I purchase two MAX31850KATB+ thermocouple modules on AliExpress.com for about $10.00 USD shipped to USA. These chips are available new from parts houses, but at significantly higher costs.

Here's some screenshots from the AliExpress.com store.
<img width="958" height="518" alt="image" src="https://github.com/user-attachments/assets/ddf71085-e1d1-4f12-85aa-bdac73cc810b" />
<img width="1362" height="680" alt="image" src="https://github.com/user-attachments/assets/45d86f7a-5bc2-4af8-8788-10036bd44bfa" />
<img width="1345" height="510" alt="image" src="https://github.com/user-attachments/assets/d6223187-5807-449c-a32d-31f524c5adec" />

PCB Assembly Guidance -  Since I was transferring the chips from the thermocouple modules using a hot air rework station, I first reflowed all four 0603 SMD capacitors and one resistor using lead-free solder paste. I didn't use a solder paste stencil, but instead used magnification and a toothpick to apply a suitably sized blob amount on each pad.  After reflowing those components, I used leaded solder and solding iron to tin the PCB conductor pads approprately. For the PCB thermal pads, I observed the donor module's residual solder (after removing the donor chips from the donor modules with a hot air rework station) I flowed a similar amount of leaded solder with a soldering iron onto the PCB thermal pads.  If you have access to a hot air work station, but you're not experienced with transferring chips from one board to another, take a look at "Parts People Dell Laptop Experts" YouTube.com channel, he does a lot of them with donor boards and explains his technique and also makes it look easy.  Before soldering the Screw Terminal Connector and the 3-pin JST socket connector, I recommend testing the PCB for functionality using an Arduino or similar microcontroller development board.  I used the Adafruit.com's library and the Adafruit MAX31850 Module Learning Tutorial page which includes C++ source code needed to do functionality testing on my interface PCB. If you find a connectivity problem after testing, you may only need drag solder the MAX31850 conductor pads.

Wiring the PigTail Connector to the T-962 Controller Board -  It is much easier to remove the Controller Board from the oven cabinet to install the wires. Color Paint Pens can make keeping track of which look-alike plugs go where, especially later, during reassembly. The process is quite easy if you use three unused through-hole pads identified in this annotated photo. If you have previously installed the Dallas 18B20 mod, I recommend you remove it as well as the 4.7K ohm pullup resistor added as part of that mod.

<img width="690" height="763" alt="image" src="https://github.com/user-attachments/assets/fa76c0fa-b8ee-44de-9db3-028105fc6f17" />

You'll need to install an insulated jumper wire between the solder pad and the Unused thru-hole pad repurposed for the One Wire Data-In/Out lead.  Here's a closeup showing the one required jumper wire and PigTail leads soldered to the T-962 Controller Board.

<img width="1126" height="550" alt="DualMAX31850Kd" src="https://github.com/user-attachments/assets/2d474d6b-91aa-4e9e-a6d5-7098d19a1a96" />

Transfer the Thermocouple wires with the crimped ferrule ends from the controller board to the interface PCB. The correct left and right Thermocouples, are as seen from the front panel. Tighten the screw terminals on the now unused terminal blocks, so that they don't work free or fall out, accidently short circuit something in the future. Finally, I used an M3x8 screw to directly attach the interface PCB to the T-962 Controller Board.

<img width="1055" height="576" alt="image" src="https://github.com/user-attachments/assets/87ade166-d818-4698-b022-2987a91e9e2d" />

As for the T-962 firmware supporting this interface - Yes, it currently supports this board, however the Setup/Calibration menu settings are not supported with out further modification. The temperatures will be very close +/- 2C, which is pretty good for melting solder; but calibration can greatly improve the accuracy. I updated the Parametric Profiles firmware (found here in this Wiki; "A Firmware For Parametric Profiles"), but if your using other versions of the firmware, here are the changes that are needed to allow the Setup/Calibration Menu calibration values for Gain and Offset, to be utilized with this TC interface board. 

In file Sensor.c, find these source code lines

<img width="559" height="206" alt="image" src="https://github.com/user-attachments/assets/c03589fa-7f9e-44ab-8a9d-b32fb02fdc31" />

and make the following changes on lines commented with // ********  anotations, but ignore the line numbers on the left side.

<img width="751" height="368" alt="image" src="https://github.com/user-attachments/assets/53deccbd-3095-4633-9f2f-8ffb64ad9cea" />

That is all for the source code changes.

Oven Thermocouple Calibration -  I have not yet done the calibration on my oven.  I got started on a new project, but plan to do that soon.  Here's my thinking on calibration.  You can try measuring the temperatures inside the oven while using oven in Manual Bake Mode, where the the cold junction, Left and Right TC temperatures are displayed.  This can be done, however the over temperatures vary so much, recording calibration data is difficult, so you might need to use your phone's camera to capture exact moments for exact timing and recording data of oven temperature and the calibrated reference temperature.  It is also easier to start taking data at the highest temperature setting, as temperature will stabilize much faster there, then lower the temperature setting in a few steps, taking data for lower temperatures.  I did this method before, but it wasn't necessary.

Instead, for calibrating the interface module, I plan to use two proxy thermocouples and a distilled water bath (distilled water ice in distilled water for 0.00C, and rapid boiling distilled water for 100.0C). I will disconnect both oven thermocouples and connect the proxy thermocouples, routing them outside the oven cabinet, then use the oven's Manual Bake Mode which will display both proxy thermocouple temperatures.  I plan to update this article soon with the details.