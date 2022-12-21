# Ethernet breakout board "fix"
In order to properly boot the ESP32 you need to "fix" the breakout board - add a wire between spare pin on the header and 50MHz oscillator EN pin.
<p align="center">
  <img src="https://raw.githubusercontent.com/pilotak/eth-io/master/images/assembly/1.jpg" alt="OSC fix" height="300">
</p>
There are also versions of the Ethernet breakout board with the oscillator on the top. Following image shows where the jumper wire should be added in this case.
<p><strong>Warning: There is a version of the breakout board with the top-side oscillator that does not fit into the intended footprint. Make sure the version you are buying has the "LAN8720 Eth Board" marking above the RJ45 socket. The compatible version dimensions are 27x56(mm)<strong></p>
<p align="center">
  <img src="https://raw.githubusercontent.com/pilotak/eth-io/development/images/assembly/1a.jpg" alt="OSC fix" height="300">
</p>

# Solder components
Everything **except terminals!**, [component layout](https://raw.githubusercontent.com/pilotak/eth-io/master/images/assembly/ESP32-ETH-IO_v2.1_components.pdf) will help you out
<p align="center">
  <img src="https://raw.githubusercontent.com/pilotak/eth-io/master/images/assembly/2.jpg" alt="solder components" height="400">
</p>

# Solder jumpers
<p align="center">
  <img src="https://raw.githubusercontent.com/pilotak/eth-io/master/images/assembly/3.jpg" alt="Solder jumpers" height="600">
</p>

# Test
- first program your ESP or flash empty sketch via USB not plugged to the main board
- now it's time to test the whole board
- test again, if you skip this step and you follow on, and the error appears later, you will have to break the plastic case in order to fix it

# Make a hole for RJ45
Outline the ethernet socket and drill/file the hole
<p align="center">
  <img src="https://raw.githubusercontent.com/pilotak/eth-io/master/images/assembly/4.jpg" alt="RJ45 hole 1" height="250">
  <img src="https://raw.githubusercontent.com/pilotak/eth-io/master/images/assembly/5.jpg" alt="RJ45 hole 2" height="250">
</p>

# Short the screw lid
Substract the height of the terminal by ~8mm. You can also buy version without sides (ZD3TCS ABS V0) bu you will ended up with the space above terminals
<p align="center">
  <img src="https://raw.githubusercontent.com/pilotak/eth-io/master/images/assembly/6.jpg" alt="Screw lid 1" height="250">
  <img src="https://raw.githubusercontent.com/pilotak/eth-io/master/images/assembly/7.jpg" alt="Screw lid 2" height="250">
</p>

# File/Cut the terminals place in plastic case
You will find that fitting the terminals into the plastic case is hard, adjust this area a little
<p align="center">
  <img src="https://raw.githubusercontent.com/pilotak/eth-io/master/images/assembly/8.jpg" alt="Adjustment" height="400">
</p>

# Solder terminals
**But first insert the PCB to the top part of the case**, make sure ESP is unplugged

# Completion
- close the case with bottom part and screw down the PCB.
- plug in the ESP (tricky part, but it's possible)

# Status LED (optional)
- drill 6mm (depends on the bezel clip holder) hole
- solder wires to the LED
- crimp 2P header socket
<p align="center">
  <img src="https://raw.githubusercontent.com/pilotak/eth-io/master/images/assembly/9.jpg" alt="Status LED" height="400">
</p>

# Done
<p align="center">
  <img src="https://raw.githubusercontent.com/pilotak/eth-io/master/images/assembly/10.jpg" alt="Done" height="600">
</p>
