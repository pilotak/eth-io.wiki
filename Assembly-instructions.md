# Ethernet breakout board "fix"
In order to properly boot the ESP32 you need to "fix" the breakout board - add a wire between spare pin on the header and 50MHz oscillator EN pin.
![OSC fix](../../images/assembly/1.jpg)

# Solder components
Everything **except terminals!**, [component layout](../../images/assembly/ESP32-ETH-IO_v2.1_components.pdf) will help you out
![solder components](../../images/assembly/2.jpg)

# Solder jumpers
![Solder jumpers](../../images/assembly/3.jpg)

# Test
- first program your ESP or flash empty sketch via USB not plugged to the main board
- now it's time to test the whole board
- test again, if you skip this step and you follow on, and the error appears later, you will have to break the plastic case in order to fix it

# Make a hole for RJ45
Outline the ethernet socket and drill/file the hole
![RJ45 hole 1](../../images/assembly/4.jpg)
![RJ45 hole 2](../../images/assembly/5.jpg)

# Short the screw lid
Substract the height of the terminal by ~8mm. You can also buy version without sides (ZD3TCS ABS V0) bu you will ended up with the space above terminals
![Screw lid 1](../../images/assembly/6.jpg)
![Screw lid 2](../../images/assembly/7.jpg)

# File/Cut the terminals place in plastic case
You will find that fitting the terminals into the plastic case is hard, adjust this area a little
![Adjustment ](../../images/assembly/8.jpg)

# Solder terminals
**But first insert the PCB to the top part of the case**, make sure ESP is unplugged

# Completion
- close the case with bottom part and screw down the PCB.
- plug in the ESP (tricky part, but it's possible)

# Status LED (optional)
- drill 6mm (depends on the bezel clip holder) hole
- solder wires to the LED
- crimp 2P header socket
![Status led](../../images/assembly/9.jpg)

# Done
![Done](../../images/assembly/10.jpg)
