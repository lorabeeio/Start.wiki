This is information on the NetBlocks Lora node
[Netblocks homepage]( https://www.netblocks.eu/)

It uses a ST microcontroller and semtech LORA tranciever. To program code inside the microcontroller you can use the USB/DFU mode, or the small ARM SWD connector. 

For [DFU](https://en.wikipedia.org/wiki/Device_Firmware_Update) use [DFU Util](http://dfu-util.sourceforge.net/index.html). You also need to install the USB driver (can be done via the Zadig GUI, Download here: http://zadig.akeo.ie/). You need to connect the `BOOT0` PIN to `3V` before plugging in the USB connector in your PC to startup in DFU mode.

Alternatively, any development board with a STLINK interface can be used as a debug adapter. You may need to make an adapter cable. To make such a conversion cable, please see this link: [SWD Jtag adapter]( https://www.alexwhittemore.com/st-linkv2-swd-jtag-adapter/). Using the SWD interface allows downloading of code and interactive debugging.

Source code is found here: [NetBlocks github](https://github.com/NetBlocks/XRange)

UPDATE: The "PING/PONG" demo worked as expected using two boards. Use a 3V3 serial cable, connected to the `USART2 TX` PIN, set at *19200bps,8,N,1* to see the debug messages.


Schematic: [Schematic](http://www.netblocks.eu/wp/wp-content/uploads/2015/02/XRange_v1_2.pdf)

Use the [Em::Blocks](http://www.emblocks.org/web/) software for compiling and debugging

Export the project from MBED as a Nucleo L152 board: https://developer.mbed.org/platforms/ST-Nucleo-L152RE/
