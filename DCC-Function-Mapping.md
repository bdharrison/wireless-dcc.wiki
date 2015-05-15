

    DCC	Purpose                     Internal  Port  Pin Connector  Out   Out Conn  Resistor
    F0	Lights on/off (fwd & rev)       Y						
    F1	Bell                                  P2.1   9	J1-9        3    OUT123	
    F2	Horn/Whistle                          P2.2   10	J1-10       2    OUT123	
    F3	*Extra output (alt. to Sensor)        P2.3   11	J2-10       1    SENSOR	
    F4	Unused							
    F5	Unused	                						
    F6	Shutdown                        Y						
    F7	Automatic mode                  Y							
    F8	Audio Mute on/off                     P1.2   4  J1-4        7    OUT7	
    F9	Heavy load on/off               Y						
    F10	Unused							
    F11	Unused							
    F12	Cab lights on/off                     P2.0   8  J1-8        4    LED4         Y
								
        Forward light                         P1.3   5  J1-5        6    LED6         Y
        Reverse light                         P1.4   6  J1-6        5    LED5         Y
        *Sensor (alt. to Extra Output)	      P2.3   11	J2-10            SENSOR	
								
        Motor A                               P2.4   12 J2-9        M1   MOTOR	
        Motor B                               P2.5   13 J2-8        M2   MOTOR	
        Alt radio channel                     P2.6   19 J2-2             JMPR	
								
        VCC (3.3V)                                   1  J1-1			
        Radio: GDO2 (& LED)                   P1.0   2  J1-2			
        Radio: GDO0                           P1.1   3  J1-3			
        Radio: SCLK                           P1.5   7  J1-7			
        Radio: I2C                            P1.6   14 J2-7			
        Radio: I2C                            P1.7   15 J2-6			
        RST                                          16 J2-5			
        TEST                                         17 J2-4			
        Radio: CSN                            P2.7   18 J2-3			
        GND                                          20 J2-1			
