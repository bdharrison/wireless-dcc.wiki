# Transmitter

This DCC transmitter code extends the Garden Railways transmitter with the following additional features:

* Up to 6 pushbuttons
* All 13 DCC Functions (F0-F12)
* Radio and loco address selection via pushbuttons
* Specify which DCC functions toggle on/off
* Accessory commands to control switches etc.
* Optional full-range pot for speed control with separate reverse switch

The hardware is the same as the magazine article with the optional addition of 3 more pushbuttons.  J1 pins 8, 9 & 10 are no longer used for radio channel selection; instead connect them to pushbuttons 5, 4 and 3 respectively.  Hold down pushbuttons 4 & 5 to access DCC functions F4-F12 as shown in the table below, which also shows the function's typical usage with the [DCC decoder](./Decoder) project:

![](https://raw.githubusercontent.com/bdharrison/wireless-dcc/master/Transmitter/Pushbutton%20Labels.png)

    DCC Function    PB0   PB1   PB2   PB3   PB4   PB5   Toggle?
    F0 (lights)      X                                     Y
    F1 (bell)              X                               Y
    F2 (whistle)                 X
    F3                                 X
    F4               X                       H             Y
    F5 (auto mode)         X                 H             Y
    F6 (shutdown)                X           H
    F7                                 X     H
    F8 (mute)        X                             H       Y
    F9 (heavy load)        X                       H       Y
    F10                          X                 H
    F11                                X           H       Y
    F12 (cab light)                          X     H       Y

Hold down PB0 for 5 seconds to power off the transmitter.  Press PB0 again to turn the transmitter back on.  

The table above shows which DCC functions toggle on and off and which are only on when the pushbutton is pressed.  This default toggle behavior can be changed by modifying the values at the start of the code file.  The default locomotive address and radio channel can also be changed here.  

## Configuration

The configuration memory layout is as follows:

    @1040
    03 00 02 01 00 00 00 01 01 00 00 01 01 00 01 01
    01 00 

* 1040 & 1041: Loco Address, default 3 (03 00)
* 1042: Radio Channel, default 2
* 1043: F0 toggle flag, default 1 (=toggle)
* 1044: F1 toggle flag, default 0 (=press-and-hold)
* 1045: F2 toggle flag, default 0 (=press-and-hold)
* 1046: F3 toggle flag, default 0 (=press-and-hold)
* 1047: F4 toggle flag, default 1 (=toggle)
* 1048: F5 toggle flag, default 1 (=toggle)
* 1049: F6 toggle flag, default 0 (=press-and-hold)
* 104A: F7 toggle flag, default 0 (=press-and-hold)
* 104B: F8 toggle flag, default 1 (=toggle)
* 104C: F9 toggle flag, default 1 (=toggle)
* 104D: F10 toggle flag, default 0 (=press-and-hold)
* 104E: F11 toggle flag, default 1 (=toggle)
* 104F: F12 toggle flag, default 1 (=toggle)
* 1050: Use center-off pot for speed control, default 1 (=true)

The loco address and radio channel can also be changed using the pushbuttons.  With the transmitter powered off, hold down PB5 then press PB0 to power on. The transmitter enters 'settings' mode shown by the green LED blinking.  While in this ‘settings’ mode, use the pushbuttons to enter two digits for the radio channel followed by 3 digits for the loco address. For example, to enter radio channel 5 and loco address 19 you should enter 05019 as follows:

* Press PB0 = 0
* Hold PB4 and press PB1 = 5
* Press PB0 = 0
* Press PB1 = 1
* Hold PB5 and press PB1 = 9

The LED will stop blinking and stay on once 5 digits have been entered.  Alternatively, press PB5 & PB4 together to return to the defaults set in the code file.

## Accessory Control

An additional pushbutton (PUSH6) can be connected to J1 pin 6.  When pressed and held down, pushbuttons 0-5 will send DCC accessory commands instead of their F0-13 operation.  The DCC addresses are defined in the memory block at address 1080 and the default settings are:
PB0: Address 1, device 2, clear
PB1: Address 1, device 1, clear
PB2: Address 1, device 0, clear
PB3: Address 1, device 2, set
PB4: Address 1, device 1, set
PB5: Address 1, device 0, set

## Full range speed control

As an alternative to accessory control, a full-range pot can replace the standard center-off version and PUSH6 used as a toggle to control locomotive direction.  Reverse is selected when PUSH6 is grounded.  

This mode is enabled by changing the configuration byte at address 1050 (first byte on line 3 of hex file) from '01' to '00'.

## Power Consumption
The measured power consumption of the transmitter is 14mA at 3.2 V, dropping to around 1uA when in 'sleep' mode.  