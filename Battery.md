We will use a 12V rechargeable lithium battery from [Harbor Freight](https://www.harborfreight.com/12v-lithium-ion-battery-with-charger-57763.html).

The battery is a little more than 12V when fully charged, and will not recharge if you let it discharge below some voltage (let's say 11V, but this is an unknown right now). If you short the battery, you will get a lot of amps (maybe 40 to 100A?), enough to get your wires so hot that the insulation will melt off.  

To protect from over discharge and over current, I have designed a PCB with a fuse, a voltage monitor, and an on-off switch. The fuse usually let's enough current through to break your circuit, then the fuse blows, so don't expect it to save you from shorts, it is there to prevent fires. The voltage monitor does not turn off the battery below a certain voltage, that is up to you.  

The battery takes a few hours to charge, so it is best to leave it charging when you are not actively using it.  