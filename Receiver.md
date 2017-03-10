# Receiver

The Receiver project implements the wireless receiver but does not decode the DCC signal.  It is designed for connection to a DCC decoder & sound card, rather than directly to a motor and lights.  This is intended for wireless & battery conversion of an existing DCC-enabled locomotive.  

Note that the receiver does not store a loco address; it simply receives DCC packets from the radio and passes them all on to the DCC decoder.  If the receiver does not receive any packets for 4 seconds it will send a broadcast 'stop' packet to the DCC decoder, which should stop the locomotive regardless of its address.  If no packets are received for 33 seconds, the receiver shuts down all outputs to conserve power.  

Unlike the magazine article, the receiver uses an L6202 motor controller which can support up to 5 amps.  The layout diagram and schematic below show a board layout for this controller.  


![Receiver Layout](https://raw.githubusercontent.com/bdharrison/wireless-dcc/master/Receiver/DCC-Receiver%20Layout.png) 

Schematic:

![](https://raw.githubusercontent.com/bdharrison/wireless-dcc/master/Receiver/DCC-Receiver%20Schematic.png)
