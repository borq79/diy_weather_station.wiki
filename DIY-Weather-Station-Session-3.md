## Introduction
In this session we will focus on :
* Soldering Review
* Soldering Components to a PCB
* Soldering Wires to the Headers

## Parts List ([[See Session 1 for Order Info - Introduction|DIY-Weather-Station-Session-1]])
* 1 1x40 Pin 2.54mm Pitch Straight Single Row PCB Female Header
* 1 Photo Resistor
* 1 51k Resistor
* 1 5x7 PCB
* 8 PCB standoffs
* 1 6x6x5mm TACT Switch Push Button
* 1 DC Jack
* Wires (see below)
* Soldering Iron
* Solder
* Wire Strippers

## Wire Digram
### Wire Up
[[https://github.com/borq79/diy_weather_station/raw/master/wiki/images/wirediagram.jpg]]

### Wire Lengths
The table below shows the lengths of each wire in the digram. The color/letter corresponds to the color/letter in the digram.
[[https://github.com/borq79/diy_weather_station/raw/master/wiki/images/weatherwirelengths.png]]

### Top of PCB View
### Header Placement
[[https://github.com/borq79/diy_weather_station/raw/master/wiki/images/headerplacement.jpg]]

### Secure Header
[[https://github.com/borq79/diy_weather_station/raw/master/wiki/images/headersecure.jpg]]

### Wired Up without NodeMCU in Place
[[https://github.com/borq79/diy_weather_station/raw/master/wiki/images/topofpcbwiredup.jpg]]

### Wired Up with NodeMCU in Place
[[https://github.com/borq79/diy_weather_station/raw/master/wiki/images/topofpcbwiredupwithnodemcu.jpg]]

## Steps
1. Ensure standoffs fit into PCB holes and drill out the holes if they do not
1. Break the PCB header up into three segments
  * 2 15 pin segments
  * 1 8 pin segment
1. Place one 15 pin header from E:23 to E:09
1. Bend two of the pins on the other side of PCB slightly so that the header is loosely held without needing to hold it
1. Place the other 15 pin header from N:23 to N:09
1. Bend two of the pins on the other side of PCB slightly so that the header is loosely held without needing to hold it
1. Flip the PCB over and solder the four corners of the headers so the header is held in place
1. Place the 8 pin segment from F:01 to M:01
1. Bend two of the pins on the other side of PCB slightly so that the header is loosely held without needing to hold it
1. Flip the PCB over and solder the two ends
1. Double check the PCB layout and make sure the NodeMCU fits into the headers correctly
1. Solder all pins to the PCB (32 more solder joints)
1. Place the push button so that the feet plug into A:21, A:19, D:21, and D:19
1. Turn the PCB over and solder the 4 pins to the PCB
1. Cut two small wires (1cm) that have no insulation and bend them into a U-shape
1. Place one wire between D:21 and E:22 and solder the jumper to each pin (one on the button and one on the header) - Wire 'L' in the digram
1. Place one wire between D:19 and E:18 and solder the jumper to each pin (one on the button and one on the header) - Wire 'M' in the digram
1. Place the blue wire ('A') in F:11 and H:2
1. Fold the wire end placed in F:11 over and solder it to the E:11 (D2) pin
1. Fold the wire end placed in H:02 over and solder it to the H:01 (SDA) pin
1. Place the yellow wire ('B') in G:10 and I:02
1. Fold the wire end placed in G:10 over and solder it to the E:10 (D1) pin
1. Fold the wire end placed in I:02 over and solder it to the I:01 (SCL) pin
1. Place the black wire ('C') in F:15 and J:02
1. Fold the wire end placed in F:15 over and solder it to the E:15 (GND) pin
1. Fold the wire end placed in J:02 over and solder it to the J:01 (GND) pin
1. Place the read wire ('D') in F:15 and J:02
1. Fold the wire end placed in G:14 over and solder it to the E:14 (3v3) pin
1. Fold the wire end placed in K:02 over and solder it to the K:01 (VCC/Vin) pin
1. Insert the green wire ('E') into O:09 and R:14
1. Fold the wire end placed into O:09 over and solder it to N:09 (A0) pin
1. Place the 51K resistor in O:19 and R:19
1. Fold the wire end placed in O:19 over and solder it to N:19 (3v3) pin
1. Insert the Photoresistor into P:15 and R:15
1. Fold the leg of the Photoresistor inserted into P:15 over and solder it to the N:18 (GND) pin
1. Fold the leg of the 51K resistor inserted into R:19 down to R:15
1. Fold the wire inserted into R:14, the Photoresistor leg inserted into R:15 and the 51K resistor leg inserted into R:19 together
1. Trim all excess wire and snip any solder whiskers
1. Insert the red wire (F) into O:23 and fold it over and solder it to the N:23 (Vin) pin
1. Insert the black wire (G) into P:22 and fold it over and solder it to the N:22 (GND) pin
1. Fold up the middle leg of the DC Jack and snip it close to the jack body
1. Solder the red wire (F) to the right-most pin (farthest from the jack insert) of the DC jack
1. Solder the black wire (G) to the left-most pin (closest from the jack insert) of the DC jack
1. Insert the 8 PCB standoffs
1. Insert the NodeMCU so that the Vin and 3v3 (side with the USB connector) is facing away from the 8 pin header
1. Insert the BME280 so that the Vcc/Vin so that is aligned with the red wire on the lower PCB header

## Quality Checking
First, visually inspect the solder joints for shorts across pins, excess that might cause a short, and that everything appears connected.
If you have a Multimeter ...
1. Set it to the Ohm reading, and enable the audio tone for when there is a short.
1. Go over each pair of adjacent pins and make sure there are no shorts, or audio tones from the Multimeter
1. Make sure that the pins connected by the black, red, blue, and yellow wires are shorted/connected and do emit an audio tone
1. Put a probe in the E:@2 and E:18 pins and ensure there is no short/audio. Press the button and ensure an audio tone is emitted to indicate is correctly wired
