#### Contents 
[Introduction](#intro)<br/>
[Application programming interface](#api)<br/>
&nbsp;&nbsp;&nbsp;[C/C++ API](#io)<br/>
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
The BOPShield belongs to the family of control engineering education devices for Arduino that form a part of the [AutomationShield](https://www.automationshield.com) project. 

The BOPShield is based on an Arduino development board. The device itself is built on top of a custom-designed PCB containing all necessary electronic components for system operation. The mechanical structure consists of a rectangular platform mounted on a central universal joint and actuated by two servomotors positioned on opposite sides of the device. The servomotors are connected to the platform through mechanical linkages, allowing independent control of its inclination in two perpendicular axes.

The position of the ball is measured using a four-wire resistive touchscreen mounted on the top surface of the platform. A custom adapter PCB is used to interface the touchscreen connector with the main control board. Additional user interface elements, including push-buttons, a potentiometer, and status LEDs, are integrated into the device to enable user interaction and configuration of operating modes.

The entire assembly is supported by a set of 3D-printed mechanical components designed specifically for the device. The BOPShield represents a MIMO (Multiple-Input Multiple-Output) system, where the objective is to control the two-dimensional position of a ball rolling on the platform by adjusting its inclination along both axes. The user may select one of several predefined reference trajectories, such as center point stabilization, circular or oval motion. The device serves as a practical educational platform for the implementation and testing of various control algorithms, including PID and state-space-based controllers.
<img width="700" height="700" alt="model" src="https://github.com/user-attachments/assets/01316d54-bc77-4c5c-9707-8bba19986368" />

The 3D printed parts — the levers, motor supports and platform— are available for download as print-ready .stl [files](https://github.com/user-attachments/files/28470932/Details.zip).

 
# <a name="api"/>Application programming interface
## <a name="io"/>C/C++ API
The software interface of the BOPShield is implemented in C/C++ as part of the open-source AutomationShield Arduino ecosystem. The main functionality of the device is defined in the BOP_Shield.h header file, which declares the BOPClass class and its associated methods for communication with the hardware components. A global instance of this class, named BOPShield, is also created within the library, providing a simple and intuitive interface for users. After including the header, the system can be simply started by calling the

`BOPShield.begin();`

The begin() function initializes the basic input and output interface of the BOPShield. It configures the required Arduino pins using the pinMode() function, assigning the correct operating mode to the buttons, potentiometer, and other interface elements. After calling begin(), the BOPShield is prepared for communication with the microcontroller and ready for sensor reading and actuator control.
After initializing the shield, the calibration procedure is called by

`BOPShield.calibration();`

which is used to set both servomotors to their predefined neutral positions. This ensures that the levers are aligned correctly and the platform is positioned parallel to the table surface before operation. 

### Output
The position of the ball is obtained using the 

`BOPShield.sensorRead()`

 This function reads the measured values from the resistive touchscreen and returns them as a two-dimensional vector containing the current X and Y coordinates of the ball. The output is represented using the `BLA::Matrix<2,1>` data type, which allows the measured position to be conveniently used in control algorithms and mathematical operations.

### Input
The servomotors are controlled using the

 `BOPShield.actuatorWrite(uX, uY)`

 This function receives the required control signal and converts it into the corresponding angular position of each motor. The calculated angle values are then sent to the servomotors, allowing the platform to tilt in the desired direction and influence the motion of the ball.

Several functions are implemented in the library to define the reference position of the ball for different operating modes. These include balancing the ball in the centre of the platform, as well as generating circular and oval reference trajectories.

For trajectory tracking, the functions 

`BOPShield.circle(analogRead(_P))` 

 `BOPShield.oval(analogRead(_P))`

 were used. These functions work with predefined arrays of X and Y coordinate values, which describe the required path of the ball on the touchscreen surface. The transition speed between individual reference points is adjusted according to the value read from the potentiometer, allowing the user to change the trajectory speed during operation.

For centre balancing, the reference position is defined by the variables `rX` and `rY`. Their values correspond to the centre of the platform expressed in millimetres.


## <a name="simulink"/>Simulink API
For users who prefer graphical programming, a Simulink interface is also available for the BOPShield. This interface enables the creation of control algorithms using interconnected functional blocks and allows real-time experiments to be performed directly on the physical device. The implementation is based on the [Simulink Support Package for Arduino Hardware](https://www.mathworks.com/matlabcentral/fileexchange/40312-simulink-support-package-for-arduino-hardware), which provides dedicated blocks for communication with the Arduino platform and access to the hardware resources of the BOPShield. 

All necessary functions of the AeroShield are built into separate blocks available for use through the [Simulink Library](https://github.com/user-attachments/files/28471547/BOPShield.zip).
<img width="750" height="450" alt="library" src="https://github.com/user-attachments/assets/0a28ce83-4eb7-441b-93f1-3b84781aa088" />

The Simulink library for the BOPShield follows the same naming structure as the Arduino API. It contains separate input and output blocks, such as Reference Read, Sensor Read, Actuator Write MotorX, and Actuator Write MotorY. In addition, a complete block named BOPShield is available, representing the whole device in one Simulink block.

Unlike standard MATLAB scripts, where the Arduino is often controlled from the computer, Simulink generates C/C++ code from the created block diagram. This code is then compiled and uploaded directly to the Arduino microcontroller. As a result, the control algorithm runs directly on the hardware. At the same time, Simulink can keep a connection between the computer and the microcontroller, which makes it possible to change controller parameters during experiments, display measured data, and log results in real time.


# <a name="examples"/>Examples

## <a name="control"/>Feedback control
Feedback control enables the system to continuously compare the desired and actual states and compensate for disturbances and modelling inaccuracies. Without feedback, it would be impossible to achieve the accuracy and stability required in applications where the controlled variable is constantly changing. The Ball-on-Plate system represents a typical example of such a task, since the position of the ball is inherently unstable and requires continuous correction of the platform orientation.

The control task was implemented using two different feedback control approaches: a discrete PID controller and a Linear Quadratic Regulator with an integral action. Both controllers were designed to regulate the position of the ball on the platform and to ensure accurate tracking of predefined reference trajectories. 

To evaluate the performance of the implemented controllers, experimental data were collected directly from the physical device and transmitted to MATLAB and Simulink for visualization and analysis. The measured X and Y coordinates of the ball were recorded throughout the experiments and subsequently plotted as trajectory graphs. These graphs provide a clear representation of the behaviour of the controlled system and allow the quality of trajectory tracking to be assessed. The following figures illustrate the motion of the ball obtained with the PID and LQI for each of the predefined operating modes implemented in the BOPShield library, including centre stabilization, circular trajectory tracking, and oval trajectory tracking.
| Trajectory | PID controller | LQ controller with integral action |
|---|---|---|
| Centre balancing | <img width="550" height="350" alt="c_pid" src="https://github.com/user-attachments/assets/45f5cafc-fc72-465f-b579-1c7ea200ec44" /> | <img width="550" height="350" alt="lq_c" src="https://github.com/user-attachments/assets/7765228b-5c78-4042-95ac-d4e24c79f939" /> |
| Circular trajectory | <img width="550" height="350" alt="cir_PID" src="https://github.com/user-attachments/assets/4f177ccb-607b-4538-9798-a6ca98f862fe" /> | <img width="550" height="350" alt="lq_cir" src="https://github.com/user-attachments/assets/5ab20396-ad4c-42ae-869e-b46d47c66804" />|
|Oval trajectory |<img width="550" height="350" alt="o_PID" src="https://github.com/user-attachments/assets/88910fa1-1ee3-4a49-ad69-48ce75761e33" />|<img width="550" height="350" alt="lq_ov" src="https://github.com/user-attachments/assets/339902e8-f24b-4b93-808a-e239e18a48c3" />|

## <a name="identification"/>System identification

AeroShield represents a single-input single-output (SISO) system, where the manipulated input is the voltage of the motor, $u(t)$, which translates into the lift force generated by the propeller, $T(t)$, while the controlled variable is the angular deflection of the pendulum, $\theta$, which is measured by the rotary sensor. The mechanical part of the system\textquotesingle{s} dynamics can be described by the following ODE:

$ml^2\ddot{\theta}(t) = -mgl\sin\theta(t) - b\dot{\theta}(t) + lT(t)$,

where $m$ and $l$ denote the pendulum's mass and length, respectively, $g$ denotes the gravitational acceleration, and $b$ is the coefficient of viscous damping in the rotary bearing joint. 

The worked example `AeroShield_Ident_Greybox.m` <!--LINK-->takes the experimental data and searches for the unknown parameters of the first-principle model based on both, nonlinear and linearized and state-space representation of the aforementioned ODE. 
The input-output data for system identification were obtained by applying an amplitude-modulated pseudo-random binary sequence (APRBS) excitation signal. The unknown parameters are then found by a grey-box estimation procedure utilizing an appropriate search method implemented in MATLAB's System Identification Toolbox. The resulting models provide a very good match to the measured data as indicated in the figure below. 

<img src="https://github.com/AnnaVargova/AutomationShield_wiki/blob/master/fig/Aero/identification.svg" width="700">


# <a name="hardware"/>Detailed hardware description
The AeroShield is an open hardware product, you are free to make your own device. If you come up with improvements, please let us know so we can improve our design as well. The discussion below should help you to improvise a similar setup for experimentation on a breadboard or perforation board. You may even order a professionally made PCB by a PCB fabrication service.

## <a name="circuit"/>Circuit design

Following the electronic schematics, the voltage for the motor **M1** is supplied from an external source through the barrel jack connector on the Arduino board, while the power supplied to motor is controlled by the low-side MOSFET transistor **Q1** which receives a PWM signal from Arduino pin D5 through the \SI{1000}{\ohm} current limiting resistor. Floating states are handled by a 10kΩ pull-down resistor **R9**, while a diode **D1** ensures back electromotive-force (EMF) protection. Operating voltage of the motor is 3.7V, hence a buck-down converter **U1** steps down the voltage using resistors **R1**, **R2** and **R3**, capacitors **C1** and **C2**, and coil **L1** layout. The microchip **U2** is responsible for measurement of the current drawn by the motor, by comparing the voltage drop across the shunt resistor **R4**. There is also a 10kΩ pull-down resistor **R5** on the output of the current monitor, and the VIN+ and V+ pins feature filter capacitors **C3** and **C4**. The magnetic encoder is integrated into the breakout PCB with two capacitors, and connected to the I2C bus connectors of the Arduino (SDA, SCL). Finally, there is a potentiometer **POT1** with a small plastic shaft that may be used to manually set the desired reference angle signal. The electronic schematics was designed in the free version of [DIPTrace](https://diptrace.com/). You may download the circuit schematics of the AeroShield from [here](https://github.com/cenculis/Bakalarka/files/8740608/Scheme_AeroShield.zip).

<img src="https://github.com/AnnaVargova/AutomationShield_wiki/blob/master/fig/Aero/scheme.svg" width="700">


## <a name="parts"/>Parts
To make an AeroShield either on a PCB or on a breadboard you will need the following parts or their similar equivalents:

| part      | name                | Type/Value/Note          | PCS   |
|---------- |-------------------- |--------------------------|-------|
|(b),(e) |PCB (shield + breakout)|FR4, 2 layer, 1.6mm thick|2|
|(k),M1 |Motor |High-speed DC coreless motor  7mm×15mm, 3.7V, 1mm shaft|1|
|(l)  |Propeller| 4-blade propeller with ∅30mm|1|
|AS1 |Magnetic encoder | AS5600, 12-bit on-axis magnetic rotary position sensor|1|
|(d)  |Disc magnet|∅6mm,  2.5mm thick|1|
|(f)  |Plastic ball bearings | IGUS BB-694-B180-30-ES|2|
|(g)  |Carbon rod|70mm long, circular cross-section ∅ 4mm ×∅ 3mm, 1m|0.07|
|(i)  |Carbon rod|100mm, square cross-section, 4mm × 3mm, 1m |0.1|
|(c),(d),(h),(j) |3D printed parts|3D printed, 49g of PETG filament, print time of 5:37h|4|
|U1   |Buck converter|TPS56339, 3A output synchronous buck converter|1|
|U2   |Current sensor|INA169, high-side, unipolar, current shunt monitor|1|
|POT1 |Potentiometer|10kΩ ca14|1|
|     |Turning knob|5mm×18.7mm, e.g. ACP 14187-NE|1|
|Q1   |MOSFET|PMW45EN2, 30V, N-channel trench MOSFET, SOT23 |1|
|R1   |Resistor|30Ω, 5%, SMD, 0805 |1|
|R2   |Resistor|40kΩ, 1% SMD, 0805|1|
|R3,R5,R9 |Resistor|10kΩ, 1% SMD, 0805|3|
|R4   |Resistor|100mΩ, 1%,  shunt resistor, SMD, 0805 |1|
|R6,R7 |Resistor|4.7kΩ, 5%, SMD, 0805 |2|
|R8   |Resistor|100Ω, 5%, SMD, 0805|1|
|C1,C2,C4,C1B |Capacitor|0.1µF, SMD, 0805 |4|
|C3   |Capacitor|22µF,50V, SMD, 0805 |1|
|C2B  |Capacitor|10µF, SMD, 0805 |1|
|D1   |Diode|1N4001 DO-214, 50V, 1A|1|
|J1   |Connector (sensor)|FFC, 0.5mm, 4-pin|2|
|     |FFC cable (sensor)|4-pin, min 15cm|1|
|L1   |Inductor|10µH, SPM6530T-100M-HZ|1|
|     |Connector (motor)|2×1pin, 0.1" pitch|1|
|     |Jumper cable (motor)| min. 35cm|1|
|     |Header (motor)|2×1pin, 0.1" pitch|1|
|     |Screws|DIN 912, 4pcs. M3×40, 4pcs. M4×15|8|
|     |Nuts|DIN 934, M4 |4|

Note that the total cost of the above components and thus of the entire AeroShield is no more than $25 excluding labor, postage and soldering material.

## <a name="pcb"/>PCB
The printed circuit board was also designed in the freeware version of the [DIPTrace](https://diptrace.com/) CAD software. The PCB is two-layer. The DIPTrace PCB layout and circuit schematics can be downloaded [here](https://github.com/gergelytakacs/AutomationShield/files/8824259/Scheme_AeroShield.zip), respectively, while the ready-to-manufacture Gerber files with the NC drilling instructions are available from [here](https://github.com/gergelytakacs/AutomationShield/files/8824254/PCB_AeroShield_gerber.zip).


The assembled shield is fixed mechanically and electrically to the Arduino board through stackable header pins. The location of the components is also illustrated in the PCB layout below. The pendulum body is attached through 4 pre-drilled holes made in the manufacturing process.  

<img width="400" alt="pcbFront" src="https://user-images.githubusercontent.com/92367957/171640017-257f9730-7933-43dc-b859-c6a584ab54bb.png">
<img width="400" alt="pcbBack" src="https://user-images.githubusercontent.com/92367957/171640015-b1f4ba0d-4261-4057-9ce1-0551d9962055.png">
<img width="250" alt="pcbBreakoutFront" src="https://user-images.githubusercontent.com/92367957/171640020-cb860d15-e6b9-4ddf-b16b-c4c352bc1ddb.png">
<img width="250" alt="pcbBreakoutBack" src="https://user-images.githubusercontent.com/92367957/171640018-47f52e6f-9d3e-4d1f-ba76-3981ca17e30b.png">

# <a name="about"/>About
This shield was designed and created as a bachelor's thesis at the Institute of Automation, Measurement and Applied Informatics. The Institute belongs to the Faculty of Mechanical Engineering (FME), Slovak University of Technology in Bratislava in 2021/2022.

## <a name="authors"/>Authors
* 3D-model design: Peter Tibenský
* Hardware design: Ján Boldocký, Erik Mikuláš, Denis Skokan, Peter Tibenský, Anna Vargová, Dávid Vereš, Tadeas Vojtko and Gergely Takács
* Software design: Peter Tibenský, Anna Vargová and Gergely Takács
* Wiki documentation: Peter Tibenský, Erik Mikuláš and Gergely Takács