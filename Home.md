# Laboratory Report for Lab 5 of BAE305 Spring 2026
# Lab 5 – Transistors As Switches
By: Ada Lasley and Allison Lundy

Submitted 3-3-2026
# Introduction
The objective of this lab was to get hands-on experience with using diodes and bipolar junction transistors (BJT). In this lab, we built four circuits--an LED directly connected to a switch, an LED connected to a transistor and switch circuit, an LED connected to a transistor and potentiometer, and a motor connected to a transistor and potentiometer. For each circuit, we measured the voltages across the different components and calculated the currents through the components. 


# Methods/Tests
Before any circuits were built, the values of the resistors set to be used were measured and compared against their allowed tolerance. The first circuit built was made off of the reference seen below in Image 1 as provided in the lab manual. The actual circuit used for this lab is also included in the next image. The voltages at each “T” point labeled in image 1 were taken with respect to ground while the LED was both on and off. By subtracting each point from the previous, voltage drops can be calculated. These values were then used to find current. 


<p align="center">
  <img width="286" height="655" alt="Screenshot 2026-03-01 at 9 51 20 PM" src="https://github.com/user-attachments/assets/f9f4794b-a94b-4109-abaa-2b703f7dd7a1" />
<br>
  <em>
  <br> Image 1. Reference circuit diagram for circuit 1 </em>
</p>

<p align="center">
  <img width="400" height="600" alt="C1 LED on Close-up" src="https://github.com/user-attachments/assets/eaa178f4-7265-4684-9199-a49159f1082e" />
<br>
  <em>
  <br> Image 2. Circuit 1 </em>
</p>

The next circuit, shown in  image 3 was made off of a reference also provided in the lab manual depicted below. As with the last circuit, voltages were taken at each point shown in the reference diagram once with the LED on and the LED off. These values were then used to find current through various resistors. 

<p align="center">
  <img width="520" height="726" alt="Screenshot 2026-03-01 at 9 59 08 PM" src="https://github.com/user-attachments/assets/6c8f4b94-12b3-47d3-8a41-5e89c8044e8b" />
<br>
  <em>
  <br> Image 3. Reference diagram for circuit 2 </em>
</p>


<p align="center">
  <img width="400" height="600" alt="C2 LED off" src="https://github.com/user-attachments/assets/338a156f-e8d6-440c-adfc-fef63f0b6d35" />
<br>
  <em>
  <br> Image 4. Circuit with the LED turned off </em>
</p>

<p align="center">
  <img width="400" height="600" alt="C2 LED on" src="https://github.com/user-attachments/assets/eb142996-2af3-4919-8241-61b1b7e88e5e" />
<br>
  <em>
  <br> Image 5. Circuit with the LED turned on </em>
</p>

The next to last circuit was then built based on the reference diagram provided via lab manual. The circuit used for measurements can be seen after in  image 6. The LED was set to four different “levels” based on how much the potentiometer was set to: the lowest brightness, 2 midpoints, and the highest brightness. The voltages across each T point and component were taken or calculated. Then, the current through LED1 and R1 were calculated at each brightness level as well as the gain. 

<p align="center">
<img width="505" height="621" alt="Screenshot 2026-03-01 at 10 03 09 PM" src="https://github.com/user-attachments/assets/86700331-70fc-4063-8701-ba7119efa1da" />
<br>
  <em>
  <br> Image 6. Circuit reference diagram for circuit 3 </em>
</p>

<p align="center">
<img width="400" height="600" alt="C3 LED on" src="https://github.com/user-attachments/assets/e17cf8f0-6e8e-46eb-b326-c323289c4ad7" />" />
<br>
  <em>
  <br> Image 6. Circuit 3 </em>
</p>


The last circuit was made based on a reference diagram given in the image below provided by the lab manual. This circuit as made in actuality is shown after the reference, and the voltages were measured across the T points, R1, and M1 based on the slowest voltage and highest voltage as well as two intermediate values. Current based on these speeds through M1 and R2 were calculated as well as the gain. These currents are what the graphs displayed in the results section are based on. 



<p align="center">
<img width="482" height="521" alt="Screenshot 2026-03-01 at 10 06 25 PM" src="https://github.com/user-attachments/assets/f03ad8fc-ed4d-44d7-9f2d-9eb44a46735b" />
<br>
  <em>
  <br> Image 7. Reference diagram for circuit 4 with the motors </em>
</p>

<p align="center">
<img width="400" height="600" alt="Circuit w motor" src="https://github.com/user-attachments/assets/9677c4a6-b67b-4fec-bdbc-cd62a6e04111" />
<br>
  <em>
  <br> Image 8. Circuit 4 </em>
</p>


# Results

Before building anything, we first used the DMM to measure the resistance of each resistor to ensure that they were within tolerance.

**Table 1: True Values of Resistors**
| Stated Value (ohms) | True Value (ohms) |
|:-- | --:|
|270| 269|
|1000| 988|
|2.2| 2.3 |

_Table 1. Displays the resistors' stated values and their true measured values. The true values are what will be used in later calculations._

We initially read the 2.2 ohm resistor as being outside of tolerance, but because the value is so small, it was actually just the inherit resistance of the DMM's wiring that made it seem out of tolerance. Once we subtracted the resistance of the wires that we measured by touching the leads together, the resistor had a resistance of 2.3 ohms and was confirmed to be within tolerance.

For the first circuit with the LED connected directly to the switch, the DMM was used to record the voltages at the test points. Then, the values across each component and the current through the LED were calculated.

**Table 2: Measurements in a Circuit with an LED directly connected to a switch**
|Test Point |Voltage (Switch ON) |Voltage (Switch OFF)|
|:--- | :---: | ---: |
|T1|	4.99|	4.99|
|T2|	2.722|	5|
|T3|	0.003|	2.8|
| | | |
|**Component**| **Voltage Across (Switch ON) (V)**| **Voltage Across (Switch OFF) (V)** |
|R1	|2.268|	-0.01|
|LED1	|2.719|	2.2|
|S1	|0.003|	2.8|
| | | |
|	|**Current Through (Switch ON) (A)**|**Current through (Switch OFF) (A)** |
|LED1	|0.008431227|	-3.71747E-05|

_Table 2. Displays the measured and calculated voltages and currents for circuit 1._

The Voltage Across values were calculated by subtracting the values of the control points on each side of the component and the Current Through values were calculated by dividing the Voltage Across value by the measured resistance of the resistor in the circuit.

Next, we built the second circuit and measured/calculated values for it. The Voltage Across and Current Through values were calculated in the same way as described above, with I<sub>R2</sub> being calculated with the voltage across R2 and the resistance of R2 and I<sub>LED1</sub> being calculated with the voltage and current across R1.

**Table 3: Measurements on a circuit with an LED Connected Through a Transistor**
|Test Point |Voltage (Switch ON) |Voltage (Switch OFF)|
|:--- | :---: | ---: |
|T1	|4.99	|5|
|T2	|2.735|	5|
|T3 (VCE)	|0.023	|2.82|
|T5 (VBE)|	0.692	|0|
|T6	|4.99|	0|
| | | |
|**Component**| **Voltage Across (Switch ON) (V)**| **Voltage Across (Switch OFF) (V)** |
|R1	|2.255|	0|
|LED1	|2.712|	2.18|
|R2	|4.298|	0|
|S1	|0	|5|
| | | |
|	|**Current Through (Switch ON) (A)**|**Current through (Switch OFF) (A)** |
|LED1 (Ic)|	0.0083829	|0|
|R2 (Ib)	|0.004350202|	0|

_Table 3. Displays the measured and calculated voltages and currents for circuit 2._

Next, we built the third circuit and measured/calculated values for it. The Voltage Across and Current Through values were calculated in the same way as described above, with I<sub>R2</sub> being calculated with the voltage across R2 and the resistance of R2 and I<sub>LED1</sub> being calculated with the voltage and current across R1. The gain was calculated by dividing I<sub>c</sub> by I<sub>B</sub>.

**Table 4: Controlling LED Current using a Transistor**
|Test Point|	Voltage (Dim LED)(V)	|Voltage (Midpoint 1)(V)	|Voltage (Midpoint 2(V))	|Voltage (Bright LED)(V)|
|:--- | :---: |:---: |:---: | ---: |
|T1	|4.98	|4.99	|4.98|	4.98|
|T2	|4.98|	4.93	|4.53|	2.889|
|T3 (VCE)|2.668|	2.483|	1.985|	0.187|
|T5 (VBE)|0.432|	0.512|	0.567|	0.618|
|T6	|0.43	|0.516|	0.584|	0.68|
| | | |				
|**Component**|	**Voltage Across (Dim LED)(V)**	|**Voltage Across (Midpoint 1)(V)**|	**Voltage Across (Midpoint 2)(V)**	|**Voltage Across (Bright LED)(V)**|
|R1	|0	|0.06|	0.45	|2.091|
|LED1|	2.312	|2.447|	2.545|	2.702|
|R2	|0.002|	0.004	|0.017|	0.062|
| | | |				
|	|**Current Through (Dim LED)(A)**	|**Current Through (Midpoint 1)(A)**	|**Current Through (Midpoint 2)(A)**	|**Current Through (Bright LED)(A)**|
|LED1 (Ic)|	0	|0.000223048|	0.001672862	|0.007773234|
|R2 (IB)	|2.02429E-06|	4.04858E-06	|1.72065E-05|	6.2753E-05|
|Gain (Ic/IB)|	0|	55.0929368|	97.22282965|	123.8702482|

_Table 4. Displays the measured and calculated voltages and currents for circuit 3._

Here are the graphs of IB, IC, Gain, and VCE vs. VT6:
<p align="center">
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/34d0fdc5-cc1f-4d2e-b472-f0586e4456b2" />
<br>
  <em>
  <br> Graph 1. Shows a plot of IB vs VT6. </em>
</p>

<p align="center">
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/d30024e0-c894-4214-86a9-416747653217" />
<br>
  <em>
  <br> Graph 2. Shows a plot of IC vs VT6. </em>
</p>

<p align="center">
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/b8bd7ed2-c4a4-4fa7-b32f-13de20be7f1a" />
<br>
  <em>
  <br> Graph 3. Shows a plot of gain vs VT6. </em>
</p>

<p align="center">
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/200b4b64-b749-445b-8249-e7980ae70c7b" />
<br>
  <em>
  <br> Graph 4. Shows a plot of VCE vs VT6. </em>
</p>

For these graphs, we see an exponential increase in current with an increase in VT6, a linear increase in gain with an increase in VT6, and a linear decrease in VCE with an increase in gain. 


Next, we built the third circuit and measured/calculated values for it. The Voltage Across and Current Through values were calculated in the same way as described above, with I<sub>R2</sub> being calculated with the voltage across R2 and the resistance of R2 and I<sub>LED1</sub> being calculated with the voltage and current across R1. The gain was calculated by dividing I<sub>c</sub> by I<sub>B</sub>.

**Table 5: Controlling Motor Current and Speed using a Transistor**
|Test Point|	Voltage (Slow Motor)(V)	|Voltage (Midpoint 1)(V)	|Voltage (Midpoint 2)(V)	|Voltage (Fast Motor)(V)|
|:--- | :---: |:---: |:---: | ---: |
|T1|	4.89|	4.88|	4.9|	4.87|
|T2|	4.88|	4.85|	4.89|	4.9|
|T3 (VCE)|	3.56|	1.897|	1.171|	0.419|
|T5 (VBE)|	0.93|	0.757|	0.763|	0.744|
|T6|	1.24|	1.14|	1.163|	1.306|
| | | |				
|**Component**|	**Voltage Across (Slow Motor)(V)**	|**Voltage Across (Midpoint 1)(V)**|	**Voltage Across (Midpoint 2)(V)**	|**Voltage Across (Fast Motor)(V)**|
|R1|	0.01|	0.03|	0.01|	0.03|
|M1|	1.32|	2.953|	3.719|	4.481|
|R2|	0.31|	0.383|	0.4	|0.562|
| | | |				
|	|**Current Through (Slow Motor)(A)**	|**Current Through (Midpoint 1)(A)**	|**Current Through (Midpoint 2)(A)**	|**Current Through (Fast Motor)(A)**|
|M1 (Ic)	|0.004347826|	0.013043478|	0.004347826|	0.013043478|
|R2 (IB)	|0.000313765|	0.000387652|	0.000404858|	0.000568826|
|Gain (Ic/IB)|	13.8569425|	33.64740606|	10.73913043|	22.93052762|

_Table 5. Displays the measured and calculated voltages and currents for circuit 5._

Here are the graphs of IB, IC, Gain, and VCE vs. VT6:

<p align="center">
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/98fa6ead-f3d9-4c14-9d6e-06e9074ef3c8" />
<br>
  <em>
  <br> Graph 5. Shows a plot of IB vs VT6. </em>
</p>

<p align="center">
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/a8b5c140-fbcd-483c-8824-2bfe8ef882a0" />
<br>
  <em>
  <br> Graph 6. Shows a plot of IC vs VT6. </em>
</p>

<p align="center">
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/cb545db0-6e06-49a0-9e04-6c00672360ef" />
<br>
  <em>
  <br> Graph 7. Shows a plot of gain vs VT6. </em>
</p>

<p align="center">
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/29d4d5b2-50d0-4025-b256-1fe567cd3c6a" />
<br>
  <em>
  <br> Graph 4. Shows a plot of VCE vs VT6.  </em>
</p>

For these graphs, a general bowl-shaped distribution is observed for the IB, Ic, and Gain graphs, showing a higher IB Ic and gain towards the lowest and highest ends of Vt6. The graph of VT3 vs VT6 shows an irregular pattern. 


# Discussion
In this lab, several circuits were tested to compare current and voltage behavior across LEDs and a DC motor under different operating conditions. In Circuit 1 and Circuit 2, the measured current through the LED was nearly identical, which makes sense because both circuits used a 5V supply and a 270 Ω resistor before the LED. Small differences in measured values were likely due to an inconsistent measurement tool placement. When the transistor switch was turned on in Circuit 2, the measured VCE was low (around 0.19 V at the bright LED setting), which matches the expected saturation region behavior, where VCE at saturation is typically around 1.2 V or less. This confirms that the transistor was fully saturated during LED operation. In Circuit 4, the measured VCE of the transistor driving the motor in the fast setting was 0.419 V, which is slightly higher than the 0.187 V drop seen in the bright LED circuit. This difference is reasonable because the motor draws a much larger current (approximately 13 mA) compared to the LED circuit’s 7.8 mA, causing greater voltage drop across the transistor. Since the switch used in earlier circuits is rated for up to 200 mA and 30 V, it could theoretically support the motor directly; however, using a transistor switch remains important to handle current amplification and protect the control signal from higher current draw. Overall, the data confirms that the transistor effectively operated as a saturated switch in both LED and motor circuits, with expected variations in voltage and current due to load characteristics.


# Conclusion
In conclusion, the most important thing that we learned from this lab was how to set up a transistor in a circuit. After completing this lab, we have learned how to connect the transistor into a basic circuit and how to use a potentiometer dial alongside it in order to manipulate motor speed and brightness of an LED. In making and measuring these 4 circuits, we gained more of an understanding of how transistors effect the circuit elements around them and how their behavior changes depending on the circuit elements present.



