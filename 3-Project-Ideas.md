# Three Project Ideas for the ECE411 Practicum Project
This page is for listing three ideas for our ECE411 Practicum Project, one of which we'll pick to develop.

**Idea 1: Physical Disk Player**

Description: The Physical Disk Player (PDP) is a device that plays a disk whose data has been physically set by the user. First the user must have a physical disk (created by us) that can have its bits altered by hand (think Lego). Then they must insert the disk into the device, which will decode the disk and play music/tones based off the given data.

Controller: ATmega32

Sensors: Photodiodes and IR LEDs for capturing data. Switches/knobs for controlling power, speed, and volume.

Actuators: A motor to spin the disk and a speaker to play the audio.


**Idea 2: Soldering Pen**

Description: The soldering pen uses an active tip with an attached thermocouple sensor. This is connected to a controller which supplies or restricts current to keep the temperature at a set level. Temperature controls are handled through a small LCD screen and two push buttons. Power would be supplied by a wall wart in the first iteration.

Controller: Atmega32

Sensors: Thermocouple sensor, push-buttons

Actuators: Heat control from transistor switch