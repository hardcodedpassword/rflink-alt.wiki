Warema vertical shades:

The Warema shades have longer pulses and hence there was a need to adjust both max pulses (to 1000) and max pulse time to 7500. with those values, the following sample commands work:

**Up:**
t:1:1,588,176,90,87,89,87,177,176,177,88,89,175,89,87,89,87,89,87,89,87,90,87,674,88,89,175,177,175,90,87,177,88,89,88,88,88,586,176,177,88,88,88,88,88,89,175,90,87,89,87,586

**Down:**
t:1:1,586,176,90,87,90,87,177,176,177,87,89,175,90,87,89,87,89,87,90,87,177,88,586,87,89,176,177,176,89,87,177,87,89,88,88,88,586,176,177,87,89,87,89,87,89,175,90,87,90,87,587

**Stop:**
t:1:1,587,88,88,176,89,87,177,176,177,88,88,176,89,87,89,87,177,88,88,176,674,88,88,176,177,176,89,87,177,88,88,88,89,88,585,176,177,87,89,88,88,88,88,176,89,87,89,87,586

As one can see from this, the first and last pulse is quite long and hence the need to stretch the limits to capture these. These will work without repetitions. 

Note that both one will need to use the a serial monitor to capture the correct commands for ones own remote as the sequence also contains an ID string which is unique for each remote.