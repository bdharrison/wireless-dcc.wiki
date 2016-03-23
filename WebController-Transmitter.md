The transmitter uses an unmodified AIR Booster Pack from Anaren with no extra components or jumper settings.  Simply program the MSP430 and solder it onto the board.  

The transmitter will accept commands (described below) over the serial port.  The commands control the sending of DCC commands by the wireless transmitter.  The hardware UART of the MSP430 uses P1.1 (pin 3) as RX and P1.2 (pin 4) as TX.  You can test the commands by using the LaunchPad serial port emulator and connecting a terminal program to the USB serial port of the LaunchPad, set to 9600 baud.  Note that the TX/RX jumpers on the LaunchPad need to be set **horizontally**, not vertically, for the hardware UART.  

The software keeps a table of up to 10 addresses, used for locomotive and accessory addresses.  The transmitter cycles through this table, transmitting speed and function commands for each used entry in succession.  

The following commands may be sent over the serial port.  Note that every command must be followed by a newline (enter key).

    x                               Clear all entries from table
    c<address>                      Clear loco address from table, e.g. "c11"
    e<address>                      Clear accessory address from table, e.g. "e1"

    l<address>S<speed>F<functions>  Add or update loco with speed and functions, 
                                    where <speed> is between 0 and 32 and 
                                    <functions> is a bit map of enabled functions
                                    e.g. "l11S5F5" sets speed to 5 and enables F0 & F2
    l<address>S<speed>              Add or update loco with speed, e.g "l11S5"
    l<address>F<functions>          Add or update loco with functions, e.g "l11F5"

    a<address>A<activate?>D<device> Add or update accessory with activation and device ID,
                                    e.g. "1A1D0" clears switch at address 1

    s                               Stop all locomotives
    f                               Update flash memory
    r<channel>                      Set radio channel, e.g. "r3"
    p                               Print table or loco & accessory entries, e.g. "p" returns:
                                           11S0F1
                                           256S1F0
                                           258S1F0
                                    (Note accessory addresses have 256 added to them)


    