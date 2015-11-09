
Note the port mappings have been changed to be the same as the GRW magazine article:

    DCC	Purpose                     Internal  Port  Pin Connector  
    F0	Lights on/off (fwd & rev)       Y						
    F1	Bell                                  P1.3   5	J1-5        
    F2	Horn/Whistle                          P2.6   19	J2-2       
    F3	Extra output                          P2.2   10	J1-10       
    F4	Unused							
    F5	Automatic mode	                Y						
    F6	Shutdown                        Y						
    F7  Unused                							
    F8	Audio Mute on/off                     P1.4   6  J1-6	
    F9	Heavy load on/off               Y						
    F10	Unused							
    F11	Unused							
    F12	Cab lights on/off                     P2.0   8  J1-8
								
        Forward light                         P1.2   4  J1-4
        Reverse light                         P2.1   9  J1-9
        *Sensor (or alt radio channel)	      P2.3   11	J2-10
								
        Motor A                               P2.4   12 J2-9
        Motor B                               P2.5   13 J2-8	
        *Alt radio channel                    P2.3   11 J2-10	
								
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
