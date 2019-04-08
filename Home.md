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

The Original Pi has a different IO connector to the newer boards, which may not be compatible. Job 1, check the pinouts and see if i need to stick with the original Pi hardware.

Firmware-wise, plugging in a screen and keyboard shows a whiole bunch of debug messages scrolling away (including my own WiFi password in plaintext!), but the stock raspi username and password dont work, so picking away at the firmware will be a big more tricky.