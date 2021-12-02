### Welcome to the SiriControlDevialet wiki!

This project is about creating appropriate equipment and software to control a Devialet Expert (Pro) player through Apple Homekit and Siri.

The main idea is the following:

The Devialet players can be controlled through the serial interface at the back of the player. The serial commands can be issued by a small device such as a Raspberry Pi equipped with a serial extension board or USB device.

On the Raspberry Pi, commands can be executed through a script (perhaps a Python script). The scripts can be called from outside the Raspberry Pi through a call from a Homebridge plugin. The Homebridge plugin will interface these commands to Homekit and Siri and this way the Devialet player can be controlled through Homekit.  

In addition, in case a user uses the Devialet player in combination with an Apple TV, a solution will be developed.

The Devialet Remote uses RF to control the player and therefore the volume buttons on the Apple TV remote cannot be associated with the Devialet player.

To overcome this problem, an IR receiver can be attached to the Raspberry Pi, allowing control of the Devialet through an IR remote control device. This device can be the Apple TV, which allows for this functionality.

All hardware and software elements of this project will be posted in this Wiki as it is being developed.

### Resources:

[Serial on Raspberry Pi](https://pimylifeup.com/raspberry-pi-serial/)
[Sending strings over Serial](https://forums.raspberrypi.com/viewtopic.php?t=219490)
