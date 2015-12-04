#### Complete circuit
The complete circuit diagram can be found in pdf format [here](https://github.com/thomasdob/tdstat/blob/master/schematic.pdf). The circuit is split up into separate functional blocks in the discussion below.

#### Voltage reference
The circuit draws its power (+5V) directly from the USB bus. R1 and U9 (TL431) form an adjustable shunt voltage reference; the reference voltage is generated between the cathode and anode of U9 and can be adjusted by R2 (a 25-turn precision trimpot). This voltage is then divided by precision resistors R3, R4 and R5. R2 should be adjusted so that the voltage on the R3/R4 junction (<code>V_REF_2.4V</code>) is exactly 2.40V. The voltage on the R4/R5 junction will then be exactly 1/10th of the that, and is buffered by the voltage follower U1A to result in the <code>V_REF_240mV</code> reference.

![Voltage reference](https://github.com/thomasdob/tdstat/blob/master/docs/schematic_part1.png)

#### Control amplifier and potentiostatic feedback
The control amplifier, U1B, forms the heart of the circuit. It will output whatever voltage is necessary to get the feedback voltage on its inverting input equal to the DAC voltage on its non-inverting input. The working electrode of the cell is connected to the output of U1B through R10 (which is necessary for the stability of the galvanostatic mode) and K1, which allows to connect or disconnect the cell from the driving current of the potentiostat (if K1 is off, the cell is not driven and one can measure the open-circuit potential).

Between WE and CE, the potential is measured and used for potentiostatic feedback. WE and RE are respectively connected to unity-gain buffers U3A and U3B, to ensure that both electrodes have a very high input impedance. The potential difference on the outputs (0 to 4.8V) is divided by three in the voltage divider formed by R11, R12 and R13, so that the voltage over R12 (0 to 1.6V) falls within the maximum range of the ADC (2.048V). The potential difference is also fed into the differential amplifier formed by U2A and R14, R15, R16 and R17. The chosen precision resistor values give it a gain of exactly 1/2, so that the 0->4.8V potential difference is converted into a 0->2.4V voltage referenced to ground. This voltage is the potentiostatic feedback signal.

In potentiostatic mode, K2 is not energized, and the control amplifier receives feedback from the potentiostatic feedback signal. To prevent oscillation and ensure stability, the bandwidth of the control amplifier is limited by R21 and C7 (rejecting any frequencies above approx. 200 Hz), and the output is loaded by a snubber network consisting of R9 and C8. The control amplifier drives the working electrode to get the feedback signal equal to the DAC voltage applied to its non-inverting input, allowing control over the applied potential between WE and RE by setting the apppropriate DAC voltage:

U<sub>WE</sub> - U<sub>RE</sub> = 2×V<sub>DAC</sub>
![Control amplifier and potentiostatic feedback path](https://github.com/thomasdob/tdstat/blob/master/docs/schematic_part2.png)

#### Transimpedance amplifier (galvanostatic feedback)
U2B converts the current though the counter electrode into a proportional voltage on its output. This is achieved in a transimpedance amplifier configuration, where one of four possible precision resistors R22-R25 can be selected by relays K3-K6 in order to switch current ranges. To convert positive and negative currents into a single-ended feedback voltage, the non-inverting input of U2B is connected to <code>V_REF_240mV</code>, so that zero current corresponds to a 240mV output. A positive current I (into the CE) *decreases* this voltage by I×R<sub>sense</sub> (where R<sub>sense</sub> is the selected ranging resistor), while a negative current *increases* it by this amount. This means that the signal cannot be directly used for negative feedback into the inverting input of the control amplifier, as it does not have the correct sign. To correct for this, U4A "mirrors" this signal around <code>V_REF_240mV</code>. When K2 is energized, the control amplifier takes the output of U4A as feedback, thereby switching the circuit to galvanostatic mode. In this mode, the current is determined by the DAC voltage:

I = (V<sub>DAC</sub> - 240 mV)/R<sub>sense</sub>

![Transimpedance amplifier (galvanostatic feedback)](https://github.com/thomasdob/tdstat/blob/master/docs/schematic_part3.png)

#### Microcontroller, DAC, and ADC
Digital interfacing is handled by U7, a Microchip PIC16F1459 microcontroller programmed with the firmware that can be found [here](https://github.com/thomasdob/tdstat/blob/master/firmware/). Firmware can be updated by connecting an ICSP programmer (e.g. the PICkit2) to the programming header P3. U7 communicates with the DAC and ADC via the I<sup>2</sup>C protocol, and with the host computer via the USB bus. Its other I/O pins are used as digital outputs which drive the cell switching, mode switching, and current ranging relays.

U6 is a MAX5217 digital-to-analog converter with 16-bit resolution. Because its reference input is tied to the 2.4V reference voltage, its full range spans 0 to 2.4V. This full range is only used in potentiostatic mode; in galvanostatic mode, the useful range in output voltage is ±150 mV from the 240 mV reference (i.e. a range of 90 mV to 390 mV); higher currents are achieved by selecting a higher current range.

U8 is a MCP3422 analog-to-digital converter with two differential, programmable-gain channels that have a configurable resolution of maximum 18 bits. Channel 1 measures the potential between the working and reference electrodes; with a gain of 1, the ADC has a measurement range of ±2.048V which results (due to the divide-by-three resistor network R11-R12-R13) in a measurable potential range of ±6.144V. Channel 2 determines the current by measuring the voltage difference over the transimpedance amplifier's ranging resistor; with a gain of 8, it has a full-scale measurement range of ±256mV, of which only ±150 mV is normally used. The DAC's sampling speed depends on the selected resolution; in 18-bit mode, about 270 ms per sample per channel is required, while for lower bit depths the conversion is much faster.

The <code>CELL ON</code> LED lights up when K1 is energized, i.e. when the cell is connected to the control amplifier. The <code>MODE</code> LED is a dual-color red/green type; it lights up green when the device is in potentiostatic mode, and orange when in galvanostatic mode.

![Microcontroller, DAC, and ADC](https://github.com/thomasdob/tdstat/blob/master/docs/schematic_part4.png)
