Welcome to the T-962 improvements wiki!

(Some discussions started in the Hackaday thread here: http://hackaday.com/2014/11/27/improving-the-t-962-reflow-oven/ )

Image of the modification of the internal controller board to be able to do cold-junction compensation (large image if downloaded):
![DS18B20 temperature sensor for cold-junction compensation in the T-962 reflow oven](wiki/images/tempsensor-mod.jpg)

The white ISP connector closest to the red LED is not the standard one as I wanted a sixth pin (to the far right) that is hooked up to 3.3V so I have a target voltage reference for my UART interface. Never a good thing to drive UARTs on SoCs if the SoC itself is not powered.

Main menu:
![Main menu](wiki/images/newmainmenu.jpg)

Edit Custom profile mode:
![Bake mode/manual UI](wiki/images/editprofile.jpg)

Bake/manual setpoint mode:
![Bake mode/manual UI](wiki/images/bakemode.jpg)

Select profile UI:
![Select profile UI](wiki/images/selectprofile.jpg)

Reflow UI after having completed a reflow cycle:
![Initial reflow run with basic UI](wiki/images/first-reflow.jpg)
