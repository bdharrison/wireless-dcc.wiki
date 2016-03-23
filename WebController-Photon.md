The serial port of the transmitter can be connected to the serial port of a [Photon Board](https://docs.particle.io/datasheets/photon-datasheet/).  This enables a web URL to send commands via the Photon to the Transmitter.  

Connect the Photon serial1 TX (pin 3) to the Transmitter RX (pin 3), and the Photon serial1 RX (pin 4) to the Transmitter TX (pin 4). Then power on both boards.  

The Photon should be programmed with the code contained in TrainControl.ino.  The function locoControl sends commands to serial1, which is connected to the transmitter.  locoControl is exported as a Particle function, which means that posting data to the device URL will cause this function to be executed.  The following example uses curl to post a command to the transmitter:

`curl https://api.particle.io/v1/devices/<myid>/locoControl -d "access_token=<mytoken>" -d "args=l11S19"`

returns

    {
      "id": "<my device id>",
      "last_app": "",
      "connected": true,
      "return_value": 0
    }

For test purposes the code echoes the traffic on serial1 to the USB serial connection.  This allows  commands to be seen and sent by attaching a terminal emulator to the Photon serial port.  

See the [HTML example](./WebController-HTML) for an example posting data to the Photon.  