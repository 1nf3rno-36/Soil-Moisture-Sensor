---
title: "Soil moisture sensor "
github: "https://github.com/1nf3rno-36/Soil-Moisture-Sensor"
description: "A soil moisture sensor that checks the moisture level of soil and then uses LEDs and an oled to signal this. I am building it because it helps me water my plants on time before the soil dries too much."
created_at: "2026-11-13"
total_time: "9h 36m"
---

# November 24, 2026: Started schematic
<!-- fabricate:entry 3877 -->

I just started the schematic and imported some footprints and symbols. Spent time researching what parts i needed and where they were, reviews etc. Asked copilot for the best microcontroller and sensor type. Started netting in the schematic. so yeah 


![](https://fabricate.hackclub-assets.com/a90698c1132451323b40f03ce0e9c9439c1fd761c765ddb3107382bc2df100d9/image-png/image.png)

**Total time spent: 30m**

# November 25, 2026: Finished PCB
<!-- fabricate:entry 3906 -->

I finished the pcb schematic with the ESP32 C3 Super Mini, a o.96 inch oled, 2 leds, and a 1x3 pin header where the capacitive soil sensor is going to go. Then i netted it all up and kaboom. yh nothing funny there. then i created a simple rectangular board outline and arranged the components before routing on F.Cu and B.Cu and adding mounting holes 4mm wide. So yeah. Everything is through hole to make my life easier. Next up, BOM.


![](https://fabricate.hackclub-assets.com/c04511b53c47bea09e3b32312660f359fb01eb472ff4b4547569efa7d9a896d5/image-png/image.png)
![](https://fabricate.hackclub-assets.com/a804c5bad602e2392c69f4c59af33787050b14e9e5e2ce71f8303e49e2dbc9d1/image-png/image.png)
![](https://fabricate.hackclub-assets.com/ca3d5e951cff8e313965f29b190576b2bca949bbd6950de29debcd0daabf0078/image-png/image.png)

**Total time spent: 1h**

# November 26, 2026: CODED THE CODE FOR THE CODE
<!-- fabricate:entry 3984 -->

I wrote all the necessary firmware. It includes:

-Variables for all the pins and moisture values and one for the analogue output of the sensor
-Libraries for the OLED display
-If statements for possible moisture levels, printing faces to the oled and lighting up the LEDs.

![](https://fabricate.hackclub-assets.com/b38880c2081a60c684e879a578f58d66c863c9620b322885e411cb5887368900/image-png/image.png)
![](https://fabricate.hackclub-assets.com/4edd0bd7c13a65b039779d563c7ecf447112c61686db99a2f474ba2cf1cf796e/image-png/image.png)

**Total time spent: 1h**

# November 27, 2026: Actually finished PCB
<!-- fabricate:entry 4047 -->

I finished attaching all the 3D models onto the pcb and made an adjustment to the position of the microcontroller. Imported the 3D models from other sources like SnapEDA and GrabCAD.

![](https://fabricate.hackclub-assets.com/030cc09409b18b60c98bfbbaabdd082f2e47c4f1c8f6ab1340986d486b00432c/image-png/image.png)

**Total time spent: 30m**

# November 29, 2026: I can't finish the PCB, can I? Also, CAD.
<!-- fabricate:entry 4206 -->

I ACTUALLY finished the PCB by changing the 3D model a bit to show how the soil moisture sensor will be connected to a cable and connect out of the PCB by the cable and not be flat against it. I then spent SOOOOOOOOOOOOOOOOOOOOOOOOO long making my first ever case (Onshape) because I kept failing but eventually, I got something to show for all that effort. I need to finish by adding the M4 screws in and putting it all together in the assembly, but lots of progress so far on it. Made sure I added 0.2mm tolerance and 0.3 for the screws (just to be safe). Also I should probably make it more clear about the cable thingy on the CAD as it looks kinda confusing.

![](https://fabricate.hackclub-assets.com/5264a748ddd625643847466256311f177f42eccf46fb426f4ebc05fbe6b50568/image-png/image.png)
![](https://fabricate.hackclub-assets.com/9499aced8ce3be5f7171912fff9faad7a7543b58b05ef9e44a2461c3d5444ec8/image-png/image.png)
![](https://fabricate.hackclub-assets.com/4ad881dfd29d5ea7db92adda33d464f6e2daa3cc565462deaf136ac8657d1c12/image-png/image.png)
![](https://fabricate.hackclub-assets.com/3d1511ace5de29ba243f36efbac9c7e5728568f540df61b7a302b537e2bbba29/image-png/image.png)

**Total time spent: 2h**

# December 2, 2026: ACTUALLY FINISHED CAD AND PCB
<!-- fabricate:entry 4441 -->

I finally finished my PCB properly by just changing the mounting hole diameter to 3.2mm as im gonna be using M3 screws. It took me some time but i figured out how to change the dimensions of a shape in kicad. Then i moved on to the case where i again adjusted all the Onshape sketches to have 3.2mm hole diameters and then i added a small extrude so that the solder bit of a pcb that extends has space. I also changed the bottom extrude dimension so that combined with the pcb's thickness it would equal 6.3mm to fit a 6 mm M3 screw. And that is about it. Althoug i was crashing out when the mate connectors were not mating in the assmebly.

ALSO HUGE NOTICE:

A LOT OF PEOPLE HAVE BEEN SAYING : "WHY DOES THE PCB GO INTO THE SOIL LIKE THAT? YOU CAN'T SEE THE OLED."

THE 3 PIN HEADER CONNECTS TO A CONNECTOR WHICH THEN CONNECTS TO THE SENSOR WHICH THEN GOES INTO THE SOIL. IT SOUNDS CONFUSING SO I ADDED A VERY PRECISE AND CLEAR PICTURE BELOW.

![](https://fabricate.hackclub-assets.com/a0b21765e677c3ccbbd54047ce41c73e1c19e235cd14c626fb9cd96293886ac8/image-png/image.png)

![](https://fabricate.hackclub-assets.com/fdbe2de30511bd21f82b93a8583e2aea4ac29edfa2ed50d1e61b66158789639d/image-png/image.png)

**Total time spent: 1h**

# December 4, 2026: Finished the design (finally)
<!-- fabricate:entry 4665 -->

I finally finished everything. I started by making a goofy model on Onshape just to show how the soil moisture sensor is going to connect to the PCB and how it will go into the soil. I also added a gap in the side of the bottom part of the case so that a USB-C cable can connect into the ESP32. I then spent some time getting Gerber files and it took some time as it was my first time doing this. I added that to my BOM and then spent a lot of time finding all the other parts at cheap prices but not dodgy items. I finished that then did my README with some images as well and that's it. YAY!
![](https://fabricate.hackclub-assets.com/7b64b5c5f0407081a868ad16beefc2379b31ec15e154f278924dff431f04cca3/image-png/image.png)
![](https://fabricate.hackclub-assets.com/4a718dc9b11948d908829f43fa4abf3c37392dcfc2718b2b95047c5c80677376/image-png/image.png)
![](https://fabricate.hackclub-assets.com/d3964065dcfa9fc95287c1155b73f64522287f76621eac3551eed6b8cc6e9f51/image-png/image.png)

**Total time spent: 3h**

# December 9, 2026: Updated BOM
<!-- fabricate:entry 5647 -->

I lowered the tier to Tier 5 but then realised I did not have enough money, so I then removed the 3D printing price as it was not necessary anymore and then I realised that the BOM was wrong, so I updated the screenshot and prices as well as links there too. Whew

![](https://fabricate.hackclub-assets.com/60de110420263e7c639d6d6e5bb6a2476061acbbf35a5428a2a2abacda23b82c/image-png/image.png)

**Total time spent: 24m**

# December 10, 2026: Updated screenshots
<!-- fabricate:entry 5761 -->

I FINALLY finished as I just quickly got new screenshots for the two carts as they were unclear and cutting some things out and then I did some BOM updating (again).
![](https://fabricate.hackclub-assets.com/14a2717e0e7bcd31bc93897de6189e10a15e566ecbeb1fd6d13ef353c250cae5/image-png/image.png)

**Total time spent: 12m**



