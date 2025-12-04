#### Contents 
[Introduction](#intro)<br/>
[Application programming interface](#api)<br/>
&nbsp;&nbsp;&nbsp;[C/C++ API](#io)<br/>
&nbsp;&nbsp;&nbsp;[MATLAB API](#matlab)<br/>
&nbsp;&nbsp;&nbsp;[Simulink API](#simulink)<br/>
[Examples](#examples)<br/>
&nbsp;&nbsp;&nbsp;[Feedback control](#control)<br/>
[Detailed hardware description](#hardware)<br/>
&nbsp;&nbsp;&nbsp;[Circuit design](#circuit)<br/>
&nbsp;&nbsp;&nbsp;[Parts](#parts)<br/>
&nbsp;&nbsp;&nbsp;[PCB](#pcb)<br/>
[About](#about)<br/>
&nbsp;&nbsp;[Authors](#authors)<br/>


# <a name="intro"/>Introduction
The FurutaShield belongs to the family of control engineering education devices for Arduino that form a part of the [AutomationShield](https://www.automationshield.com) project. 

The FurutaShield is based on an Arduino development board with a standard R3 pinout. The device consists of a custom PCB (b) carrying a 3D-printed main body (c) that holds the stepper motor(d). The pendulum is formed by horizontal (h) and vertical (j) carbon rods joined by a 3D-printed elbow (i). The horizontal arm is coupled to the motor shaft through a second elbow (e), which also carries a magnetic encoder (f) for position measurement. A 3D-printed component (k) at the end of the vertical rod holds an additional mass (l), improving modularity. While the vertical pendulum rotates freely, the horizontal arm is in this version constrained by the sensor cable length.



 FOTO FURUTY

The 3D printed parts — the main body, elbows, mass holder — are available for download as print-ready .stl [files](****). 

 
# <a name="api"/>Application programming interface
## <a name="io"/>C/C++ API
The application programming interface (API) serving the device is written in C/C++ and is integrated into the open-source [AutomationShield Arduino library](https://github.com/gergelytakacs/AutomationShield). This library includes header files for all available devices from the AutomationShield family. The `FurutaShield.h` header file contains the forward declaration of the `FurutaShield` for hardware interface methods. An `FurutaShield` object is initialized from within this header. After including the header, the system can be simply started by calling the

`FurutaShield.begin(int microstepp = 32);`

method, which sets the analog reference to external. This way the 3.3V rail connected to the reference pin acts as the maximum for the 10-bit built-in ADC ensuring compatibility with non-AVR boards. The method also calls the Wire library for the I<sup>2</sup>C bus functionality required for the sensor.In addition to this, the method also configures the stepper motor microstepping, with the default value of 32 dividing each full step into 32 smaller steps, which increases angular resolution and enables smoother motion.
## <a name="simulink"/>Simulink API

# <a name="examples"/>Examples

## <a name="control"/>Feedback control

## <a name="identification"/>System identification

# <a name="hardware"/>Detailed hardware description


## <a name="circuit"/>Circuit design

Following the electronic schematics, the voltage for the motor **M1** is supplied from an external source through the barrel jack connector on the Arduino board, while the power supplied to motor is controlled by the low-side MOSFET transistor **Q1** which receives a PWM signal from Arduino pin D5 through the \SI{1000}{\ohm} current limiting resistor. Floating states are handled by a 10kΩ pull-down resistor **R9**, while a diode **D1** ensures back electromotive-force (EMF) protection. Operating voltage of the motor is 3.7V, hence a buck-down converter **U1** steps down the voltage using resistors **R1**, **R2** and **R3**, capacitors **C1** and **C2**, and coil **L1** layout. The microchip **U2** is responsible for measurement of the current drawn by the motor, by comparing the voltage drop across the shunt resistor **R4**. There is also a 10kΩ pull-down resistor **R5** on the output of the current monitor, and the VIN+ and V+ pins feature filter capacitors **C3** and **C4**. The magnetic encoder is integrated into the breakout PCB with two capacitors, and connected to the I2C bus connectors of the Arduino (SDA, SCL). Finally, there is a potentiometer **POT1** with a small plastic shaft that may be used to manually set the desired reference angle signal. The electronic schematics was designed in the free version of [DIPTrace](https://diptrace.com/). You may download the circuit schematics of the AeroShield from [here](https://github.com/cenculis/Bakalarka/files/8740608/Scheme_AeroShield.zip).

<img src="https://github.com/AnnaVargova/AutomationShield_wiki/blob/master/fig/Aero/scheme.svg" width="700">


## <a name="parts"/>Parts
To make an AeroShield either on a PCB or on a breadboard you will need the following parts or their similar equivalents:

| part      | name                | Type/Value/Note          | PCS   |
|---------- |-------------------- |--------------------------|-------|

Note that the total cost of the above components and thus of the entire AeroShield is no more than $25 excluding labor, postage and soldering material.

## <a name="pcb"/>PCB

# <a name="about"/>About
This shield was designed and created as a bachelor's thesis at the Institute of Automation, Measurement and Applied Informatics. The Institute belongs to the Faculty of Mechanical Engineering (FME), Slovak University of Technology in Bratislava in 2021/2022.

## <a name="authors"/>Authors
* 3D-model design: Peter Tibenský
* Hardware design: Ján Boldocký, Erik Mikuláš, Denis Skokan, Peter Tibenský, Anna Vargová, Dávid Vereš, Tadeas Vojtko and Gergely Takács
* Software design: 
* Wiki documentation: 