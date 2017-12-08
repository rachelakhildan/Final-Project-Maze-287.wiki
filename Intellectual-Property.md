Everything is code that we wrote ourselves except for code written below:

We got all of our VGA pins from Ricky.

Kevan Pigott helped us get to the settings to get us the block diagram.

Ross Cortino helped us implement the clock which involved the following lines of code:

> moveBlock:process(CLK_1Hz)
> begin
> if rising_edge(CLK_1Hz) then

This helped us start to realize that we needed a clock in order to move our block where we were able to build from there.
