# Why?

***

Lately I have been deeping more deeper into hardware, and wanted a bit more challenge. This after a small USB-C project on a STM32 uC, flashing through SWD, but it seems you can debug through there too. 
Gues what, the NRF52 has also a SWD debug port to flash it's firmware and debug.
For this you need a JLINK by Segger, however I don't own this hardware, the STLink v2 can flash STM32 products only. so how?
With Raspberry Pi and OpenOCD, you where able to flash it's firmware and debug memory addresses and update UICR using the GPIO on the RPI, this also works for many devices such as STM32 etc..
This kinda really wants me to do some deep dive into the firmware, and upload modified or custom code onto them. 

It's now 2024, in 2022 I tried to do modification but I had no idea where to start and if it would work, so I pickup this project again and start digging around again.

# test