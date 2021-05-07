To integrate with Home Assistant a simple way is to use the MySensor integration to activate the rflink-alt. Make sure you use the right path for the rflink device.
For each button, you then make a script using shellcommand with the following (sample) data. (make sure you split into two commands within the script):

stty 57600 < /dev/serial/by-id/usb-1a86_USB2.0-Serial-if00-port0
echo -e "t;t;10;20,31,60,61,30,61,30,61,30,31,60,31,60,31,60,31,60,61,30,31,60,61,30,31,60,31,60,61,30,31,60,31,60,61,30,61,30,61,30,61,30,61,30,31,60,61" > /dev/serial/by-id/usb-1a86_USB2.0-Serial-if00-port0

IMPORTANT: change the device path and the command to your own