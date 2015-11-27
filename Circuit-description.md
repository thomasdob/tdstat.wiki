#### Complete circuit
The complete circuit diagram can be found in pdf format [here](https://github.com/thomasdob/tdstat/blob/master/schematic.pdf). The circuit is split up into separate functional blocks in the discussion below.

#### Voltage reference
The circuit draws its power (+5V) directly from the USB bus. R1 and U9 (TL431) form an adjustable shunt voltage reference; the reference voltage generated between the cathode and anode of U9 can be adjusted by R2 (a 25-turn precision trimpot) and is subsequently divided by precision resistors R3, R4 and R5. R2 should be adjusted so that the voltage on the R3/R4 junction (<code>V_REF_2.4V</code>) is exactly 2.40V. The voltage on the R4/R5 junction will then be exactly 1/10th of the that, and is buffered by the voltage follower U1A to result in the <code>V_REF_240mV</code> reference.

![Voltage reference](https://github.com/thomasdob/tdstat/blob/master/docs/schematic_part1.png)

#### Control amplifier and potentiostatic feedback path
The control amplifier, U1B, forms the heart of the circuit. It will output whatever voltage is necessary to get the feedback voltage on its inverting input equal to the DAC voltage on its non-inverting input. The working electrode of the cell is connected to the output of U1B through R10 (which is necessary for the stability of the galvanostatic mode) and K1, which allows to connect or disconnect the cell from the driving current of the potentiostat (if K1 is off, the cell is not driven and one can measure the open-circuit potential).

Between WE and CE, the potential is measured and used for potentiostatic feedback. WE and RE are respectively connected to unity-gain buffers U3A and U3B, to ensure that both have a very high input impedance. The resulting voltage difference is divided in three by R11, R12 and R13, so that the voltage over R12 falls within the maximum range of the . 

![Control amplifier and potentiostatic feedback path](https://github.com/thomasdob/tdstat/blob/master/docs/schematic_part2.png)

#### Transimpedance amplifier (galvanostatic feedback)

![Transimpedance amplifier (galvanostatic feedback)](https://github.com/thomasdob/tdstat/blob/master/docs/schematic_part3.png)

#### Microcontroller, DAC, and ADC

![Microcontroller, DAC, and ADC](https://github.com/thomasdob/tdstat/blob/master/docs/schematic_part4.png)
