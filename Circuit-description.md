### Complete circuit
The complete circuit diagram can be found in pdf format [here](https://github.com/thomasdob/tdstat/blob/master/schematic.pdf). The circuit is split up into separate functional blocks in the discussion below.

### Voltage reference
The circuit draws its power (+5V) directly from the USB bus. R1 and U9 form an adjustable shunt voltage reference; the reference voltage generated between the cathode and anode of U9 can be adjusted by R2 (a 25-turn precision trimpot) and is subsequently divided by precision resistors R3, R4 and R5. R2 should be adjusted so that the voltage on the R3/R4 junction (<code>V_REF_2.4V</code>) is exactly 2.40V. The voltage on the R4/R5 junction will then be exactly 1/10th of the that, and is buffered by the voltage follower U1A to result in the <code>V_REF_240mV</code> reference.

[[https://github.com/thomasdob/tdstat/blob/master/docs/schematic_part1.png]]

### Control amplifier and potentiostatic feedback path

[[https://github.com/thomasdob/tdstat/blob/master/docs/schematic_part2.png]]

### Transimpedance amplifier (galvanostatic feedback path)

[[https://github.com/thomasdob/tdstat/blob/master/docs/schematic_part3.png]]

### Microcontroller, DAC, and ADC

[[https://github.com/thomasdob/tdstat/blob/master/docs/schematic_part4.png]]
