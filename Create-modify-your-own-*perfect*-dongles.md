# Notice
***
Before doing any of these modifications, I'm not responsible for any damage or broken/bricked devices. However you will able to unbrick a device if something goes wrong with firmware upload/download. 


As updating the firmware through USB is alittlebit out of the question right now, it needs signed keys to actually update the firmware the normal way using nrftool that sits inside the win32 folder in lighthouse tools within steamvr.
The bootloader prevents updating the dongle if it doesn't have the correct signature. nor, clones that doesn't have UICR perfectly setup are also not able to update. Once NRFTool triggers DFU mode on the dongle, the dongle will just reset instead going into DFU mode, once in DFU mode it should enable a Serial Port connection, this is used for pushing the binary file to the device.. which doesn't do so.

Through SWD you can access the flash as many time as you want, even lock it or fully erase it. With lock you cannot access the flash memory but only clear it, so your firmware is sort of "protected" but there are ways to bypass this as this done by glitching the device. (which we dont have to do that luckily)


# Creating from scratch
***
In this section I will be using the HolyIOT NRF52840 module, and the official Nordic Developer Dongle PCA100059. Both are working fine for being in use as Watchman Dongles, however, the HolyIOT modules needs some fine soldering, or even a PCB design (which I didnt). the PCA100059 dongle is ready to use, but also it lacks certain pins. I did some firmware modification specific for the PCA100059 to get access to those pins.

The HolyIOT module comes with no firmware, it's mainly empty, no bootloader so you need to flash the firmware through SWD, the PCA100059 has a bootloader but you might wanna get another bootloader on it that accepts UF2, or once you're on it, you could just flash the firmware directly on it instead having a bootloader.

# OpenOCD & Raspberry Pi / Connecting up.
***
I use OpenOCD with a Raspberry Pi 4, and the Bitbanged JTAG SWD driver, to update and to debug.
If you're known with Linux, then you should be fine.

Sofar I have used the command line version of RPI OS, and install OpenOCD using apt-get.
>sudo apt-get install openocd 

once installed, you need to create a new file and put the configuration down below in it. Call it like openocd-nrf.cfg

``` 
adapter driver bcm2835gpio

# Raspi1 peripheral_base address
# bcm2835gpio peripheral_base 0x20000000

# Raspi2 and Raspi3 peripheral_base address
# bcm2835gpio peripheral_base 0x3F000000

# Raspi4
bcm2835gpio peripheral_base 0xFE000000

# Raspi1 BCM2835: (700Mhz)
# bcm2835gpio_speed_coeffs 113714 28
# Raspi2 BCM2836 (900Mhz):
# bcm2835gpio_speed_coeffs 146203 36
# Raspi3 BCM2837 (1200Mhz):
# bcm2835gpio speed_coeffs 194938 48
# Raspi3 A/B+ BCM2837 (1400 MHz)
# bcm2835gpio_speed_coeffs 227428 56
# Raspi4 BCM2711 (1500Mhz):
 bcm2835gpio speed_coeffs 243704 60

# SWD GPIO set: swclk swdio
#bcm2835gpio swd_nums 23 22
adapter gpio swclk 23; adapter gpio swdio 22
bindto 0.0.0.0
transport select swd

set CHIPNAME nrf52840
source [find target/nrf52.cfg]

# Uncomment & lower speed to address errors
adapter speed 1000

init
targets

```

Select which Pi you are using, I'm using Pi4,but if you're using Pi3 just uncomment and comment out the Pi4.

Once that's done, you connect your modules like this. this exclude power circuit on the HolyIOT, in that case you should read the datasheet how to connect them up. In my case I only gave VDD_nRF 3v3, and VBUS 5V. on the PC10059 module, you can power it up through USB.

![image](https://github.com/ZuwaiiVR/Watchman_V2_detailed/assets/9972076/f87299cb-9014-4427-8dbc-f684b0e83d3b)

Once connected up, run a Terminal shell, and run 

> openocd -f openocd_nrf.cfg

where openocd_nrf.cfg is the file you just created, if anything is alright you will be prompted with:

![image](https://github.com/ZuwaiiVR/Watchman_V2_detailed/assets/9972076/5d167b4e-dfa8-42f2-b857-fa343cbfab78)

if not, check your wirings~
From here, you open a Telnet Session to your Pi's IP address on Port 4444. It can be either on the Pi, or a PC, up to you what you find best.

You can run some commands like: help
To view all available commands. Either for testing:

> halt

> nrf5 info

![image](https://github.com/ZuwaiiVR/Watchman_V2_detailed/assets/9972076/92ae5f8d-0e9b-476c-b95e-9e95426822b0)

Right now you can continue reading the other articles!


# Flashing
***

# Multiple dongles (Or so called Super Dongle)
***
In Tundra's firmware, the max dongles they support is 7 pieces all together whether this is a limit of the used USB Controller, or defined received/transmitted frequency channels during generation by SN Number. I havent reversed this part of the firmware yet but by guessing, it may also offset transmit/receive timings, as the firmware outputs also a Clock Signal to a GPIO which can be read out by a oscilloscope.

![image](https://github.com/ZuwaiiVR/Watchman_V2_detailed/assets/9972076/1676a896-6e17-4eb3-80e8-fa2dd9c0cfbd)

Apparently not every chip is equal, the NRF52840 clock's drift very slowly, this means that sending and receiving will drift and can cause transmit at the same time a packet loss, as the NRF Radio is not *perfect* with multiple receivers. this is by connecting all clock signals from dongles to a Osciliscope, the short pulse from 666hz will slowly drift. In code this clock pulse generate by HW TIMER. I assume this was used for debugging in Valve's lab, as this clock pin isn't connected anywhere. There is also a Data OUT pin, which looks like if connection is OK, the OUTPUT signal will be mostlikely HIGH. It can be a small indicator when connecting a LED to it. Since it's a Data OUT pin, a LED can be hooked up. It can be used as a simple status pin..

| ---- | --------|
| state | LED |
| ---- | ------- |
| Power up | 2/4 brightness |
| Paired with tracker | 3/4 Brightness |
| Connection interruption | unstable blinking |
| Tracker powered off | LED OFF |
 

So far when I read the reversed code, it reacts on how many packet's has been received, it may also do different things at the same time..
As for example, exposing fully to a basestation will brighten up the LED more then when the don't expose. Ofcourse, the more basestation you have, the more Data goes through..


![image](https://github.com/ZuwaiiVR/Watchman_V2_detailed/assets/9972076/b2c095f4-73c2-4c55-aff0-3ce83edf97e4)


The way that Tundra solved this issue is by adding a Sync pin to the dongles, so all the dongle's will be in sync with each other. I Assume this was already implanted in Valve's firmware inside the Index HMD, as LYM and RYB does in fact the same with the GPIO. As the SW series can go up to 7 Devices, some of the ID's will sync 180'degrees later.




# Modify current dongle
***
Insert Tundra SW4 here, soon

#