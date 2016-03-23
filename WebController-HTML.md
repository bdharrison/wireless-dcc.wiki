The locoControl.html file contains an example web page that can send locomotive and accessory commands to the Photon and on to the DCC Transmitter.  Before use you must enter your device ID on line 68 and your access token on line 69 - this can be obtained from your [Particle account](https://dashboard.particle.io/user/devices).   

    <script>
    var device = "123456789012345678901234"; 
    var accessToken = "access_token=1234567890123456789012345678901234567890";

Note that this HTML file has embedded base64-encoded versions of the graphics used on this page.  This makes the file completely self-contained, with no need to load images from a web server.  Also note that your access token is stored in this file, and **anyone** with this token can access your device and send commands to your locomotive!  For this reason I've been using [dropbox](http://dropbox.com) to copy the file amongst my devices, and have not placed it on a web server.  This works well across laptop, phone, tablet, etc.  
