# openGreenIQ
Alternative firmware for a GreenIQ smart irrigation controller

Around Christmas 2018 i received an email from Green IQ essentially saying they were closing the business and no longer supporting the GreenIQ product.

Although the servers appear to still be running, I've been having a lot of trouble with my unit since then and decided its about time to plan for the future and start working on an open source version of the firmware that drives the GreenIQ. 

I'm sure there are others in the same situation as me, and given the nature of the product, I imagine there are a few developers out there with that same intentions, so thought I'd set up this project to publically track my progress and invite anyone else to join in!

## Progress
The biggest problem with my controller specifically is that the WiFi is **really** unstable, despite not being all that far from an access point.  In an attempt to improve this situation, I have ordered a new Raspberry Pi 3 Model B+ as a development platform (mainly because I dont want to disturb the original hardware just yet as its busy watering my plants and I know this project will take a long while to get into a state I comfortable replacing it!)

There should be no reason you can't just flash the final firmware image into an orginal GreenIQ Pi, but for now having the extra horsepower will be usefull.

### Reverse Engineering
Dismantling the GreenIQ, shows that its core is an original Raspberry Pi with a USB WiFi dongle. This Pi has a “daughterboard” plugged into it that feeds power in regulated from the 24VAC PSU and connects up the relay outputs and sensor inputs

The Original Pi has a different IO connector to the newer boards, which may not be compatible. Job 1, check the pinouts and see if I need to stick with the original Pi hardware.

Firmware-wise, plugging in a screen and keyboard shows a whiole bunch of debug messages scrolling away (including my own WiFi password in plaintext!), but the stock raspi username and password dont work, so picking away at the firmware will be a big more tricky.

### Hardware
Pinout on main PI connector:
1. 3v3
2. 5v
3. TP3
4. NC
5. TP2
6. GND
7. U10-2
8. TP1
9. GND
10. F
11. U10-3
12. U10-4
13. U10-5
14. GND
15. U10-6
16. U10-7
17. Unsure (decoupled)
18. U10-8
19. U17-11
20. GND
21. U17-12
22. U10-9
23. U17-13
24. U17-10
25. GND
26. Network LED

### PI PCB
* V-1: Valve 1
* V-2: Valve 2
* V-3: Valve 3
* V-4: Valve 4
* V-5: Valve 5
* V-6: Valve 6
* MAS: Master Valve
* COM: Common
* L: Lighting Control
* F: Flow Meter
* VCC: 3v3
* S-1: Analog Sensor 1
* S-2: Analog Sensor 2
* S-3: Analog Sensor 3
* R: Rain Sensor
* GND: Ground

### GPIOs
|     Output     |     Triac    |     U10 Buffer Pin    |     U10 Input    |     rPi Pin    |     GPIO    |
|----------------|--------------|-----------------------|------------------|----------------|-------------|
|     V-1:       |     U1       |     2                 |     18           |     7          |     4       |
|     V-2        |     U11      |     3                 |     17           |     11         |     17      |
|     V-3:       |      U4      |     4                 |     16           |     12         |     18      |
|     V-4:       |     U15      |     5                 |     15           |     13         |     27      |
|     V-5:       |     U18      |     6                 |     14           |     15         |     22      |
|     V-6:       |     U20      |     7                 |     13           |     16         |     23      |
|     MAS:       |     U6       |     8                 |     12           |     18         |     24      |
|     L:         |     U8       |     9                 |     11           |     22         |     25      |
|     F:         |              |                       |                  |     10         |     16      |
|     SPI_CS:    |              |                       |                  |     24         |     10      |


### Development Tips
* Install Node.js on the pi: https://www.w3schools.com/nodejs/nodejs_raspberrypi.asp
* Setup a MySQL database (need to add instructions and schema for this!)
* Use PM2 to host the backend app, this will autoboot and auto restart if it crashes. The logs are also super useful for debug
* Dont bother trying to serve the frontend from the pi, its waaaaaay too slow. Much easier to develop on a PC and then use npm build and copy to an Apache server at /var/www/html on your pi. The backend is separate anyway, so you can develop the frontend externally and just point it at the pi.
* Use Visual Studio Code and its Remote SSH extension to allow you to develop directly on the Pi, but with a nice debug environment too!
