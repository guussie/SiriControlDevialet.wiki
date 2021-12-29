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


### Setting up the Devialet Expert

Using the Expert Configurator, set up the RS232 port as follows:

    115200 baud
    No parity bit
    8 bits
    1 stop bit
    No flow control

Identifier:

    Devialet

Command acknowledge: Yes

Auto change notification: Yes

Echo chaining: No

### Setting up IR

[to be added]

### Setting up Python 3

Install serial support for Python:

    sudo apt-get install -y python3-serial


### Setting up serial/RS232

I have used a serial HAT from ....

To find the name of the serial port:

    dmesg | grep "tty"

You should see something like this:

    pi@ExpertRemote:/dev $ dmesg | grep "tty"
    [    0.000000] Kernel command line: coherent_pool=1M snd_bcm2835.enable_compat_alsa=0 snd_bcm2835.enable_hdmi=1      bcm2708_fb.fbwidth=656 bcm2708_fb.fbheight=416 bcm2708_fb.fbdepth=16 bcm2708_fb.fbswap=1 vc_mem.mem_base=0x1fa00000 vc_mem.mem_size=0x20000000  console=tty1 root=PARTUUID=d091a409-02 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait
    [    0.001609] printk: console [tty1] enabled
    [    3.427474] 20201000.serial: ttyAMA0 at MMIO 0x20201000 (irq = 81, base_baud = 0) is a PL011 rev2

In my case, the serial file is located at and named:

    /dev/ttyAMA0

Create a test file to test sending commands through serial to the Devialet Expert:

    cd
    sudo nano test serial.py

Enter the following code:

    #!/usr/bin/env python
    import serial
    
    ser = serial.Serial(port='/dev/ttyAMA0', baudrate=115200, bytesize=8, parity='N', stopbits=1, timeout=None)
    #ser.open()
    ser.write(b'[Devialet>MUTE=1]')
    ser.close()

