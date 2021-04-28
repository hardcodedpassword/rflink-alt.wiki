To flash the firmware you need to download the Arduino IDE. This is free to download: [Arduino IDE download](https://www.arduino.cc/en/software)

Either upload the .hex file directly to the RFLink device or compile and upload.

# Upload .hex file
The repo contains the hex file that can be directly uploaded to the device. Instructions can be found here:
[Upload a hex file](https://forum.arduino.cc/t/the-simplest-way-to-upload-a-compiled-hex-file-without-the-ide/401996/2)

# Compile and upload
1. Get the code from github
2. Start Arduino
3. Within Ardunio, open the RFLink-alt sketch (File->Open)
4. Select the correct board and processor (Tools->Board... and Tools->Processor...). These should be set to Arduino Mega / Mega 2560.
5. Select the correct port (Tools->Port)
6. Hit the Upload button.

