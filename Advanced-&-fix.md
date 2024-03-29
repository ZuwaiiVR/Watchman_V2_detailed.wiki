# Specifications
***
> NRF52840 on Tundra Firmware
* Data Transfer 1mbit
* Radio Bandwidth 1Mhz
* Channels 0-80 (2400-2480mhz)
* Transmit Power +4dbm ~ -4dbm (varies on activity)
* USB Current draw 5v 0.012A +/- (active) (PCA10059 dongle)
* USB Fullspeed
* USB HID 64bytes / 500 pps
* USB PID VID  28de 2102

# Serial Number meaning
The numbers you see often for example 86CB101CCF-1YX are based on Device Address from the FICR register 0x10000000 0x0A4/0x0A8 (Factory information configuration)
These numbers are unique per chip and burned inside the chip and cannot be changed. However these numbers are not exactly the same numbers.
Afaik, these were replicated to match the older Watchman dongles with NRF24 inside.
We break out the serial numbers into parts how it is generated..

`[86] [CB 10] [1C CF]-[1][YX] `

So first we have our device Address from the FICR register follows as a unsigned 32 bit int.

`uint32_t DEVICEADDR[0] = 0xcb101e05;`

`uint32_t DEVICEADDR[1] = 0x81c29cb6;`

to create [86] we have this formula.

`uVar1 = (DEVICEADDR[0] >> 0x10 | (DEVICEADDR[1] & 0xffff | 0xc000) << 0x10) & 0x00CFFFFF;`
>creates 0x000000000086CB10

The second [CB 10] is basically a copy of DEVICEADDR[0], so we can do it like this

`uVar2 = uVar1 * 0x10000;`
>creates : 00000086CB100000

the third [1C CF] part was tricky to figure out but it seems it is a lookup table inside the binary file. 
The lookup table can be found on address 0x000E24D4 and it look like this..
![image](https://github.com/ZuwaiiVR/Watchman_V2_detailed/assets/9972076/96225186-aa06-433a-b344-b22fb4d66af3)

`uVar3 = (uint) * (ushort *)(DAT_000e24d4 + ((DEVICEADDR[0] & 0xffff) * 0x230 >> 0x10) * 2);`

>creates  : 0000000000001CC

So if you add them all up you get 

>00000086CB101CCF

from

>UVar1 : 000000000086CB10

>UVar2 : 00000086CB100000

>UVar3 : 0000000000001CCF

Next the [1] defines wether the dongle is configured as First or Last position in the (Super Dongle) configuration by physical pins shorting to ground, this also change some Synchronization pin which I will talk about later.

The [YX] I haven't look for it yet however this part changes if you configure the dongle as a Valve Radio or Valve Radio + MIC
These are the labels you probably seen if you own a Valve Index Headset, the serial number ends with [LYM] and second [RYB].
There are other labels such as [LYX] or [DYX] also available. The labels xYX (x represents number) are not available inside the Valve Index radio firmware.

On my guess, the labels might represent...

LYM - Left Main dongle + i2S Microphone (Yes this dongle is also used for Mic input on Valve Index lol) + Sync Output.

DYX - Accessory Extra tracker? + Sync Output.

LYX - Left Main dongle without Mic + Sync Output

RYB - Right + Sync Input 

1-7YX - Tundra Custom implantation

besides Tundra's implantation, I never seen the LYX or DYX labels before.


# Pins and Ports
***

# Reversing the firmware
# Data Packages, Radio config, Memory registers
# Frequencies
# Transmit Power
# Microphone