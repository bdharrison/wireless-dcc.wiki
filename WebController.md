There are three parts to the WebController project:

1. A modified version of the Transmitter project that accepts commands over the serial port instead of using the input buttons and potentiometer. This can run on the unmodified AIR booster pack.  [Transmitter details here](./WebController-Transmitter).

1. An example file for the [Photon Board](https://docs.particle.io/datasheets/photon-datasheet/) by Particle which enables DCC commands to be sent via web requests to the Photon and then through the serial connection to the Transmitter. [Photon details here](./WebController-Photon).

1. An example HTML file to demonstrate the commands; note that this file must be edited to provide your device ID and access token.  [HTML details here](./WebController-HTML).

![](https://raw.githubusercontent.com/bdharrison/wireless-dcc/master/WebController/HTML/ScreenShot.PNG)
