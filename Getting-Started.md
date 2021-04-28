With the RFLink-alt firmware flashed on your RFLink hardware connect it to your computer/raspberry using the USB cable. It will show up as a COM port.
Start communication using a terminal program. Use 57600 baud rate.

Syntax:
* "i:" - informative, from RFLink to PC
* "r:" - received message, from RFLink to PC
* "t:" - transmit message, from PC to RFLink

When connected and powered on the RFLink-alt will prompt:

`i:RFLink-alt v0.0.4`

`i:Pulse timebase/unit is 10 microseconds`

`i:https://github.com/hardcodedpassword/rflink-alt/`

# Receiving / Sniffing
When RFLink-alt receives a valid message it will output it to the COM port and it will show up in your terminate program. 
* syntax: r:[number of pulses],[pulsetime*10 microseconds]*
* Example: `r:20,10,30,10,30,10,30,10,30,10,30,10,30,10,30,10,30,10,30,10,30`
* This means that a message has been received that contains 20 pulses. The pulse times in this example are 100 and 300 microseconds long.

# Transmitting
To retransmit/copy this message use the "t" command.
* Syntax: t:[number of times to send],[pause in between messages (milliseconds)],[pulsetime*10 microseconds]*
* Example: `t:1,1,10,30,10,30,10,30,10,30,10,30,10,30,10,30,10,30,10,30,10,30`

# Retransmissions
In 433Mhz communications it is common practice to repeat a message several times since there is no guarantee that a message actually arrives correctly. Therefor if you are sniffing 433Mhz you will see these retransmission in your terminal program printed. And likewise, when copying and retransmitting a message you should transit it multiple times. For this purpose the "t:" command has a `number of times to send` and `pause in between messages` parameter.




