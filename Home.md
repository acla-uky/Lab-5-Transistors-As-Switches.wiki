# Laboratory Report for Lab 5 of BAE305 Spring 2026
# Lab 5 – Transistors As Switches
By: Ada Lasley and Allison Lundy

Submitted 
# Introduction
The objective of this lab was to get hands-on experience with using diodes and bipolar junction transistors (BJT). In this lab, we built four circuits--an LED directly connected to a switch, an LED connected to a transistor and switch circuit, an LED connected to a transistor and potentiometer, and a motor connected to a transistor and potentiometer. For each circuit, we measured the voltages across the different components and calculated the currents through the components. 


# Methods/Tests


<p align="center">
  <img width="404" height="550" alt="Screenshot 2026-02-16 at 2 41 25 PM" src="https://github.com/user-attachments/assets/ea1bfd33-4f61-46b6-8e61-f75048619936" />
<br>
  <em>
  <br> Image 10. Method of measurement of equivalent or total resistance on breadboard circuit </em>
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

We initially read the 2.2 ohm resistor as being outside of tolerance, but because the value is so small, it was actually just the inherit resistance of the DMM's wiring that made it seem so big. Once we subtracted the resistance of the wires that we measured by touching the leads together, the resistor had a resistance of 2.3 ohms and was confirmed to be within tolerance.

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
  <br> Image 10. Method of measurement of equivalent or total resistance on breadboard circuit </em>
</p>

<p align="center">
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/d30024e0-c894-4214-86a9-416747653217" />
<br>
  <em>
  <br> Image 10. Method of measurement of equivalent or total resistance on breadboard circuit </em>
</p>

<p align="center">
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/b8bd7ed2-c4a4-4fa7-b32f-13de20be7f1a" />
<br>
  <em>
  <br> Image 10. Method of measurement of equivalent or total resistance on breadboard circuit </em>
</p>

<p align="center">
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/200b4b64-b749-445b-8249-e7980ae70c7b" />
<br>
  <em>
  <br> Image 10. Method of measurement of equivalent or total resistance on breadboard circuit </em>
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
  <br> Image 10. Method of measurement of equivalent or total resistance on breadboard circuit </em>
</p>

<p align="center">
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/a8b5c140-fbcd-483c-8824-2bfe8ef882a0" />
<br>
  <em>
  <br> Image 10. Method of measurement of equivalent or total resistance on breadboard circuit </em>
</p>

<p align="center">
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/cb545db0-6e06-49a0-9e04-6c00672360ef" />
<br>
  <em>
  <br> Image 10. Method of measurement of equivalent or total resistance on breadboard circuit </em>
</p>

<p align="center">
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/29d4d5b2-50d0-4025-b256-1fe567cd3c6a" />
<br>
  <em>
  <br> Image 10. Method of measurement of equivalent or total resistance on breadboard circuit </em>
</p>

For these graphs, a general bowl-shaped distribution is observed for the IB, Ic, and Gain graphs, showing a higher IB Ic and gain towards the lowest and highest ends of Vt6. The graph of VT3 vs VT6 shows an irregular pattern. 


# Discussion


# Conclusion



