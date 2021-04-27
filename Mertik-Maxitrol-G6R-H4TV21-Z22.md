Support for Mertik Maxitrol G6R-H4TV21-Z22

The tested Maxitrol requires 7-10 signal repetitions with a 20 ms pause in between to trigger an action. Reducing below 7 repetitions, means the response will be inconsistent. Command sequences are stable which means that the following commands work for this version. There are many variants of the Mertik which means you should log the buttons on your remote and potentially change the pulse sequence. Consider experimenting with fewer and more repetitions. Pulse break between the commands are expected to be stable at 20ms, but might be worth experimenting with if you can't get your Mertik to work.
 
Sample commands:
Down:
t;10;20,31,60,61,30,61,30,61,30,31,60,31,60,31,60,31,60,61,30,31,60,61,30,31,60,31,60,61,30,31,60,31,60,61,30,61,30,61,30,61,30,61,30,31,60,61

Up:
t;10;20,31,60,61,30,61,30,61,30,31,60,31,60,31,60,31,60,61,30,31,60,61,30,31,60,31,60,61,30,31,60,31,60,61,30,61,30,61,30,61,30,31,60,61,30,61

Off:
t;10;20,30,61,61,30,61,30,61,30,31,60,31,60,31,60,31,60,61,30,31,60,61,30,31,60,31,60,61,30,31,60,31,60,61,30,61,30,61,30,31,60,61,30,61,30,61

On:
t;10;20,30,60,61,30,61,30,61,30,31,60,31,60,31,60,31,60,61,30,31,60,61,30,31,60,31,60,61,30,31,60,31,60,61,30,61,30,61,30,31,60,31,60,61,30,61