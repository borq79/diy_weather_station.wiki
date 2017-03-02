## Introduction
In this session we will focus on :
* Cutting the hole in the Altoids tin
* Glue the DC Jack and PCB to the tin
* Connect to Blynk.cc and ThingSpeak
* Review how to update our part to connect to our home Wifi
* Ensure that our parts connect to the internet, report correctly, and can act as an AP

## Parts List
* Completed PCB Board wire up
* Altoids Tin
* 2"x2" piece of scrap wood
* 1 1/4" Drill bit and Drill
* Metal file
* The ESD foam from the NodeMCU
* Gorilla Glue Gel (or equivalent adhesive that will bond metal and plastic)

## Construction
1. Remove the lid from the altoids tin by carefully bending back the tabs that hold it to the tin body
1. Choose one of the shorter sides and measure over 30mm and up 5mm from the bottom
1. Mark the intersection
1. Take the drill bit and place it firmly against the mark and press enough to slightly dent the tin
1. Place a small piece of wood in the tin tight against one of the short walls on the tin
1. Clamp down the wood so the wood and tin are stable and the wood is pressed against the tin wall
1. Drill a hole using the mark you pressed into the tin - it will drill easily and quickly
1. Remove any burrs and file the hole so it doesn't have sharp edges
1. Line the DC Jack up with the new hole and ensure it sits on the bottom of the tin yet aligns with the hole so that the DC plug will insert correctly
1. Place some glue on the DC jack and place it into place and hold it for 30 seconds
1. Take the foam from the NodeMCU and cut it vertically in half so you have to long rectangles about 1/2" wide
1. Place some glue on all four PCB Standoffs and then insert the PCB into the tin so it presses up against the DC Jack and one of the longer walls of the tin
1. Quickly insert the foam pieces on the short side and long side of the PCB (so opposite the DC jack and then side that has room)
1. Press down on all four PCB Standoffs for 30+ seconds until the glue holds
1. Let the glue dry for 24 hours
1. Place the BME280 in the correct pins, Vin, GND, SCL, and SDA - if you have a 6 pin, follow the markings on the board to make sure you orient it correctly
1. Place the NodeMCU board in so that the A0 pin goes in the pin N:09 (one end of the green wire)

The final product should something like this:
[[https://github.com/borq79/diy_weather_station/raw/master/wiki/images/finished.jpg]]

## Preparing the board for your home Wifi
You can either update the /weather.json file directly and flash it (see here), or you can use the internal web server of the Weather Station. The following is how to configure it using the internal web server.

1. Press the button on the PCB and hold it
1. Power on the board by plugging in the power - if it is already on, press the RST button on the NodeMCU
1. Wait about 5 seconds and the NodeMCU blue LED should come on
1. Go to your PC or laptop or phone and look for the AP Broadcasting via your wifi adapter/settings. It will either be 'WeatherStationAP' or 'Weather Station ABCD' where ABCD is some four character combo
1. Enter the password of either 'carylibrarypassword' or 'carylibrary'
1. Go to http://192.168.4.1/
1. Wait for the page to fully load - this can take a while sometimes
1. The following screen should appear and you can change the settings and hit 'Save'
1. When you are all done and the settings are saved, reboot the NodeMCU by pressing the reset button on the NodeMCU
1. It should reboot, connect to your wifi and start reporting to Blynk and ThingSpeak

## Troubleshooting / FAQ
### After configuration, it doesn't connect to Blynk or ThingSpeak
### How do I know it's IP once it boots?
