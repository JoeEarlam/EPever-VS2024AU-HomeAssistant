# Overview

The Epever VS2024AU has four hidden pins on the front panel, to the right of the load terminals. Tearing down a water damaged unit I thought they looked suspiciously UART-like and traced the pins back to the STM32 microcontroller. Sure enough they're UART pins, and incredibly they expose the same modbus interface that the higher end (Tracer AN etc) controllers provide, only without the modbus transceiver!

For those wishing to avoid opening their solar controller, I have designed a small enclosure that allows a seeed Xiao (I used an ESP32C3) to connect to these exposed pins via pogo pins:

![Fitted](./images/image0.jpg)

![Pogo pins](./images/image1.jpg)

# Enclosure

A FreeCAD file and .stl files are provided. Ideally this should be printed in ABS, PETG, Nylon, or other temperature and creep-resistant filament. A PLA enclosure will eventually creep away from the controller from the pressure exerted by thethe pogo pins.

# Wiring

As pictured, from left to right, the pins and the corresponding Seeed Xiao ESP32 pins they should be attached to are as follows:

1. TX - D6
2. GND - GND
3. RX - D7
4. 3V3 - Not connected

Unfortunately the 3V3 rail does not provide enough current to power the microcontroller, so power is provided from the front panel USB connectors via USB cable.

The pogo pins required are the "P75" type, specifically I used the P75-E2 type, which are approximately 16.5mm long with a 1mm shaft and a 1.3mm diameter head. Smaller head types will probably work fine, but the P75 length and diameter should be matched as closely as possible.

The pins do not need to be glued into the enclosure if the lid is being used, it will provide preload once screwed down. Make sure the solder joints attaching the wires don't protrude far past the top of the pin!

# Fitting

The Seeed Xiao enclosure can be attached with (strong) double sided tape, glue, or by using the enclosure mounting tabs as a guide to drill 1.5mm holes, then threading in 2mm self-tapping screws. There's clearance directly behind these areas so drilling is not particularly risky.

# Configuration

As far as I can tell, the VP2024AU uses the same modbus register map as the AN or B series. An example HomeAssistant yaml configuration is included, see xiao-epever.yaml. This file is for information only - it is unlikely I will be maintaining it in case of HomeAssistant API changes etc.

The below screenshot shows all of the data provided via modbus using my example config file. There may be more available, I have not dug too deep into the manual for other registers that may or may not work. The B series register map has been included for reference.

![HomeAssistant data](./images/image2.png)

# Notes

Quiescent current is neglibible: about 9mA when attached to a 12V battery.

The pogo pins might not like vibration and may eventually wear through the copper on the PCB. Mine are covered with solder from hard-wiring a USB-UART device for testing, so will have some more protection against abrasion, but I will eventually be installing this in my van and putting it to the test!

Don't use the load switch function on the HomeAssistant dashboard, it switches off the USB ports and you have to go press the button to switch them back on :-) The function has been left in the configuration in case you wish to power the Xiao externally to take advantage of this feature.


