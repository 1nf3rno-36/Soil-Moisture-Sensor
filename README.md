# Soil-Moisture-Sensor
Here is the README for my SOIL MOISTURE SENSOR. Please README (see what I did there?)!!!
# What and why?
This is a device that has a capacitive soil moisture sensor which sends an analogue input to the ESP32 C3 Super Mini which takes this and then uses a red or green led and an OLED to display the result (green led and happy OLED face means enough water). I made this because I wanted to make a simple starter project and also, I never water my plants. I don't realise when to do it and when I do, the plant is pretty cooked by then. So that is why I made this.
# Firmware
I used Arduino IDE to code the firmware and this was just some bitmap images in array form with a few if statements to decide what to display and which LEDs to light up. Not too difficult, really. I haven't put in all the values for the pins yet and the values for moisture levels, and I have only given them variable names because I will do that once I get the parts and I can then test moisture levels and confirm the pins are right.
# PCB
If you see my journals, I just can't seem to finish my PCB. Like, honestly, what was going on with me? But anyways, I made this PCB using KiCad, and it has a 0.96" OLED display, an ESP32 C3 Super Mini, a green LED, a red LED, and a 1x3 male pin header to connect to the capacitive soil moisture sensor. And I also added 3.2 mm mounting holes for a 0.2mm tolerance with M3 screws. And that's it.

[![View PCB on KiCanvas](https://hack.club/pcb-badge)](https://kicanvas.org/?repo=https://github.com/<OWNER>/<REPOSITORY>/tree/main/pcb)

Paste this: https://github.com/1nf3rno-36/Soil-Moisture-Sensor/blob/main/PCB/Soil%20Moisture%20Sensor%20Board.kicad_pcb

<img width="605" height="365" alt="image" src="https://github.com/user-attachments/assets/3a6783b2-6c5e-4f13-85da-8907b5362dd2" />

<img width="221" height="432" alt="image" src="https://github.com/user-attachments/assets/650ce486-5fca-486d-9d5b-70eb86409326" />


# CAD
Now this was so annoying. I am not the best at Onshape and so it took me around 2 and a half hours just to make a simple case. It has 8 mounting holes for the PCB to go into as well as for the cover of the case using M3 screws with 6mm length. It has a space in the middle for the PCB with some extrusions to make a bit of space for solder that sticks out of the PCB. The cover has gaps for the OLED and 2 LEDs to be seen and for the sensor to come out. I made a model in the assembly (it is so goofy) just to demonstrate how the sensor will fit in the soil and where the device will be. There is a gap in the side as well where the USB-C cable can connect into the ESP32. I also added a tuff message on the front of the case.

[https://cad.onshape.com/documents/551f4cc30ebe93e10ed3cdc3/w/b4aa662d2766386b4cd7ade5/e/d600faac6d8d4e906fd67a9a](url)

<img width="386" height="335" alt="image" src="https://github.com/user-attachments/assets/aa328fa9-6637-4ddc-94ed-5716bb8523e8" />
<img width="397" height="402" alt="image" src="https://github.com/user-attachments/assets/40652510-ac18-4d94-98e0-c650bc050b7c" />


