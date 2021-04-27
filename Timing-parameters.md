In the code there are some timing parameters we will discuss here:


* #define MIN_PULSE_TIME    85    // us - datasheet specifies that 100us is the shortest pulse the Aurel can reliably receive
* #define MAX_PULSE_TIME    6000  // us - maximum allowed pulse time.
* #define PULSE_RESOLUTION  10    // us
* #define PULSE_RESOLUTION_ROUND_CORRECTION 5 // us - used to compensate for integer rounding


The pulse resolution is the time base for all pulses. It defaults to 10 microseconds. Everything on the command interface relates to this timebase. So a value of 42 means 420 microseconds. There is one exception: the delay between pulses is specified in milliseconds and is unrelated to the pulse time base.

The maximum pulse time defines the limit of a maximum pulse length. Everything longer will be discarded and may trigger end of message or a message to be discarded.

On the other hand there is the minimum pulse time. Any pulse shorter will be discarded and may trigger end of message.