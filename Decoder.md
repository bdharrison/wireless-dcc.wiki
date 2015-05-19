# Decoder

This project implements a full wireless receiver and DCC decoder.  It can directly drive a DC motor and up to 7 function outputs.  The current version drives 7 outputs from DCC functions, as described in the [table](./DCC Function Mapping).  One input is reserved for an alternative radio frequency to be selected.

One of the outputs can be used as an input for a sensor such as a reed switch or Hall Effect transistor.  The sensor allows for 'automatic' operation when magnets are placed in the track to trigger the sensor: a single magnet will stop the locomotive and delay for 20 seconds, while two magnets will stop, delay and reverse direction.  The automatic mode is turned on and off with DCC function F5.

The decoder will automatically slow down and stop the locomotive if no wireless input is received for 4 seconds.  After 30 seconds all the outputs will be turned off to save power.  The decoder will completely shut down if no radio packets are received in 4 minutes, entering a low power mode with the radio turned off.  This mode can also be triggered with DCC Function 6.  Packets can’t be received in this state.  Toggle the sensor or alt radio input to start up the decoder, or simply power off and on again.  

Measured power consumption with the suggested components show 80mA drain at 14V when packets are being received (plus any LEDs, motor, etc.); 24mA with outputs off but radio on; and 5.75mA with the radio off.  This drain is still significant (due to the higher-voltage components and voltage converter) hence a battery on/off switch is recommended.  

The default mapping of DCC functions to features is shown in the [table](./DCC Function Mapping), but these may be easily changed by modifying the constants at the start of the file.  Set the appropriate byte to a value 0-12 to map the corresponding DCC function.  The memory layout is as follows:

    @1040
    03 00 02 04 00 01 02 FF 05 06 08 09 0C

* 1040 & 1041: loco address, default 3 (03 00)
* 1042: primary radio channel, default 2
* 1043: secondary radio channel, default 4
* 1044: DCC Function to turn on/off forward & reverse lights, default 0
* 1045: DCC Function for bell, default 1
* 1046: DCC Function for horn, default 2
* 1047: DCC Function for extra output, default FF turns off and enables sensor input
* 1048: DCC Function for automatic mode, default 5
* 1049: DCC Function for shutdown, default 6
* 104A: DCC Function for mute sound, default 8
* 104B: DCC Function for heavy load, default 9
* 104C: DCC Function for cab light, default 12 (0C)

A suggested hardware layout is shown on the diagram below.  This includes an array of 7 Darlington transistors to drive outputs.  

![](https://raw.githubusercontent.com/bdharrison/wireless-dcc/master/Decoder/DCC-Decoder.png)

Note the ULQ2001 Darlington array is mounted _underneath_ the board, to allow room for the connectors on the top side.  Pin 1 of this chip is at the bottom edge of the board.  
 