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
The AeroShield belongs to the family of control engineering education devices for Arduino that form a part of the [AutomationShield](https://www.automationshield.com) project. 

The AeroShield is based on an Arduino development board with a standard R3 pinout. The device itself is then built on top of a custom PCB with the rest of the electronic and mechanical components attached to it. The pendulum consists of a vertical and a horizontal carbon rod, connected with a 3D-printed elbow. The small coreless DC motor, commonly used for miniature drones, with a propeller, is mounted to the end of a pendulum through a 3D-printed motor connector. The rotating part of the pendulum is seated between two plastic bearings with a magnet attached to it in a 3D-printed holder. As the sensor, a Hall-effect rotational encoder is located behind the ball bearing in the axis of its rotational movement on a custom breakout PCB. The whole assembly is connected to the 3D-printed main body mounted on the PCB. The device represents a simple SISO system, where the goal is to control the angle of inclination of the pendulum by changing the lift created by the motor. The user may regulate motor thrust manually, using a potentiometer, or automatically by switching to pre-programmed trajectory. 

<p align="center">
<img width="450"  alt="AeroShield" src="https://github.com/user-attachments/assets/e601bb08-4a47-490d-ad6c-3ce67972b491" />
</p>

<p align="center">
<img width="450" alt="aero_cut" src="https://github.com/user-attachments/assets/5dd71b81-b59f-4568-9628-01ea27a55444" />
</p>

The 3D printed parts — the main body, elbow, motor holder and magnet holder — are available for download as print-ready .stl [files](https://github.com/automationshield/AutomationShield-Hardware/releases/download/AeroShield-r3.1/AeroShield_3D_parts_STL_vR3.1.zip). 






 
# <a name="api"/>Application programming interface
## <a name="io"/>C/C++ API
The application programming interface (API) serving the device is written in C/C++ and is integrated into the open-source [AutomationShield Arduino library](https://github.com/automationshield/AutomationShield). This library includes header files for all available devices from the AutomationShield family. The `AeroShield.h` header file contains the forward declaration of the `AeroClass` for hardware interface methods. An `AeroShield` object is initialized from within this header. After including the header, the system can be simply started by calling the

`AeroShield.begin();`

method launching the I2C interface and starting the magnetic encoder itself. This method also provides information about the sensor's functionality by detecting the magnet and printing to the serial port whether the magnet can be sensed or not. 
After initializing the shield, the calibration procedure is called by

`AeroShield.calibrate();`

which reads the minimal and maximal angle of the pendulum and maps these values correspondingly to percentages (0-100%) or degrees (0-360°). After calibration, the minimal angle value is stored in the form of a global variable `startAngle` for later use.

### Output
The angular displacement of the pendulum is read by

`y=AeroShield.sensorRead();` 

returning the raw angle reading, which is then mapped to an angle value in the range of 0-360°.

The current drawn by the motor is read by

`y=AeroShield.readCurrent();` 

which provides an averaged current reading in the form of a floating point number.

### Input
By supplying the input `u` in the range of 0-100% to the

`AeroShield.actuatorWrite(u);` 

method, the user can control the speed of the motor. This method also constrains the output value to avoid overflow and maps the input to an 8-bit PWM integer. The output of this method is then sent to the Arduino pin D5, which is used to deliver the PWM signal to the PCB circuitry.

Finally, a reference angle set by the user is acquired from the potentiometer by calling

`r=AeroShield.referenceRead();` 

which returns the position of the potentiometer runner as a floating point scaled to 0-100%.




## <a name="matlab"/>MATLAB API
If you cannot program in C/C++ just yet, you may want to try out the MATLAB API for the AeroShield that enables to access the hardware through the [MATLAB](https://www.mathworks.com/downloads/) command line and scripts. It utilizes the [MATLAB Support Package for Arduino Hardware](https://www.mathworks.com/matlabcentral/fileexchange/47522-matlab-support-package-for-arduino-hardware) which enables communication between the Arduino prototyping platform and the development computer.

To prevent confusion between the C/C++ and the MATLAB API, the two interfaces are as similar as possible. The MATLAB API is written in object-oriented script and the user must first create an instance from the class: 

`AeroShield=AeroShield;` 

The AeroShield device is then initialized by calling 

`AeroShield.begin('COM3','UNO');` 

which will simply load a server code to the microcontroller, unless it is not already present. This means that the closed-loop control by the API in MATLAB is not strictly real-time, since commands are transferred through the serial link between the board and the computer and may be affected by transfer speed or operating system behavior. However, being able to use the high-level MATLAB script allows you to run live experiments under this already familiar software platform and, most importantly, to create and test more advanced control frameworks with minimal effort.

The operation of the MATLAB API is otherwise completely identical to the Arduino version, mentioned before. Therefore, methods such as `calibrate()`, `actuatorWrite()` and `referenceRead()` are all implemented for the AeroShield in MATLAB library.

## <a name="simulink"/>Simulink API
An even more intuitive tool for creating control loops and perform live experiments is the Simulink API for the AeroShield. It utilizes the [Simulink Support Package for Arduino Hardware](https://www.mathworks.com/matlabcentral/fileexchange/40312-simulink-support-package-for-arduino-hardware) which supplies algorithmic units in blocks that access the core hardware functionality.

All necessary functions of the AeroShield are built into separate blocks available for use through the [Simulink Library](https://github.com/automationshield/AutomationShield/blob/master/simulink/AeroLibrary.slx) (see figure below) and may be combined with all the other available blocks to create feedback control applications.

The Simulink API custom library retains the naming convention and features for individual input and output blocks (`Reference Read`, `Actuator Write` and `Angle Read`) and a comprehensive block representing the entire device is also available ('AeroShield').

<p align="center">
<img width="697" height="138" alt="simulinkblocks" src="https://github.com/user-attachments/assets/d5f3d817-a44a-4bf2-842c-830f1c2cf695" />
</p>

In direct contrast with the way MATLAB handles Arduinos, the block scheme in [Simulink](https://www.mathworks.com/downloads/) is transcribed into C/C++, then compiled to machine code and uploaded to the microcontroller unit (MCU). In other words, code is run directly on the microcontroller. Simulink not only transcribes the block schemes for hardware, it also maintains the connection between the development computer and MCU. This way controllers can be fine-tuned in a live session, or data may be displayed and logged conveniently.

# <a name="examples"/>Examples

## <a name="control"/>Feedback control
The following sample examples were implemented in both Arduino IDE and Simulink API. The implementation in C/C++ uses the interrupt-driven sampling subsystem of the AutomationShield library. The same experiment can be conveniently launched from MATLAB and Simulink as well. The MATLAB API shall be used mainly for didactic and simulation purposes, but we do not recommend using it for research, since the computing of the control action is performed by the PC, hence the real-time execution of the instructions cannot be guaranteed. On the other hand, Simulink offers straightforward building of control loops using preprogrammed Simulink blocks. Using the Arduino IDE or Simulink API, the progress of the experiments can be followed in real-time through the Serial Plotter or a Scope block, respectively, or can be logged in MATLAB. 

Let us start with PID control, since it most certainly forms an important part of any fundamental control course. The discrete PID controller assumed in this demonstration was hand-tuned. The figure below shows the result of its real-time implementation in Arduino IDE with the help of API, plotted in MATLAB. The aeropendulum tracks the desired angle reference, set manually using the potentiometer, swiftly and accurately. The example uses the PID framework from Automation-Shield to aid the learning progress of beginners even more.

<p align="center">
<img width="900" alt="aeroshieldPID" src="https://github.com/user-attachments/assets/0edb99e5-05fe-4258-a3e8-d76960989dbb" />
</p>

Another example demonstrates the state-feedback control, in particular a linear-quadratic regulator (LQR). To design it, we used the state-space model obtained from the identification example, linearized around the angle of 45°. The controller was implemented using Simulink API, assuming calculation of angular velocity from position measurements via a finite difference method. The resulting control performance is beyond sufficient. As shown in figure below, the linear controller copes well with tracking reference output signal ranging from 20° to 75°, i.e. even far from the linearization point of the model itself.

<p align="center">
<img width="900" alt="aeroshieldLQR" src="https://github.com/user-attachments/assets/defa317c-aba3-4019-b62a-b26b92719562" />
</p>

## <a name="identification"/>System identification

AeroShield represents a single-input single-output (SISO) system, where the manipulated input is the voltage of the motor, $u(t)$, which translates into the lift force generated by the propeller, $T(t)$, while the controlled variable is the angular deflection of the pendulum, $\theta$, which is measured by the rotary sensor. The mechanical part of the system\textquotesingle{s} dynamics can be described by the following ODE:

$ml^2\ddot{\theta}(t) = -mgl\sin\theta(t) - b\dot{\theta}(t) + lT(t)$,

where $m$ and $l$ denote the pendulum's mass and length, respectively, $g$ denotes the gravitational acceleration, and $b$ is the coefficient of viscous damping in the rotary bearing joint. 

The worked example `AeroShield_Ident_Greybox.m` <!--LINK-->takes the experimental data and searches for the unknown parameters of the first-principle model based on both, nonlinear and linearized and state-space representation of the aforementioned ODE. 
The input-output data for system identification were obtained by applying an amplitude-modulated pseudo-random binary sequence (APRBS) excitation signal. The unknown parameters are then found by a grey-box estimation procedure utilizing an appropriate search method implemented in MATLAB's System Identification Toolbox. The resulting models provide a very good match to the measured data as indicated in the figure below. 

<p align="center">
<img width="900"  alt="identification" src="https://github.com/user-attachments/assets/51332163-6078-4334-ab47-2275e4894386" />
</p>

# <a name="hardware"/>Detailed hardware description
The AeroShield is an open hardware product, you are free to make your own device. If you come up with improvements, please let us know so we can improve our design as well. The discussion below should help you to improvise a similar setup for experimentation on a breadboard or perforation board. You may even order a professionally made PCB by a PCB fabrication service.

## <a name="circuit"/>Circuit design

Following the electronic schematics, the motor **M1** is supplied from an external power source through the barrel jack connector on the Arduino board. The motor supply voltage is generated by the buck converter **U1**, which steps the input voltage down to the required motor operating voltage of approximately 3.7 V. The buck converter circuit uses the inductor **L1**, capacitors **C1**–**C4**, and feedback resistors **R1** and **R4**.

The power delivered to the motor is controlled by the low-side N-channel MOSFET transistor **Q1**. The MOSFET gate is driven by a PWM signal from Arduino pin D5 through the series resistor **R3**. Floating gate states are prevented by the 10 kΩ pull-down resistor **R9**. The diode **D1** is used for voltage spike clamping and protection against transients generated by the motor.

The magnetic encoder **AS1** is integrated on the breakout PCB and is connected to the Arduino through the I2C bus lines SDA and SCL. The I2C lines are pulled up using resistors **R6** and **R7**, while the encoder supply is filtered using decoupling capacitors **C5** and **C6**. Finally, the potentiometer **POT1**, together with a small plastic knob, can be used to manually set the desired reference angle signal.

The electronic schematics was designed in the free version of [DIPTrace](https://diptrace.com/). You may download the circuit schematics of the AeroShield from [here](https://github.com/automationshield/AutomationShield-Hardware/releases/download/AeroShield-r3.1/AeroShield_electrical_scheme_vR3.1.zip).

<p align="center">
<img width="900" alt="scheme" src="https://github.com/user-attachments/assets/dc1b273f-63d9-4890-9187-260d7951aedb" />
</p>

## <a name="parts"/>Parts
To make an AeroShield either on a PCB or on a breadboard you will need the following parts or their similar equivalents:

| Name                    | Part                    | Type / Value / Note                                           | PCS  |
|-------------------------|:-------------------------:|----------------------------------------------------------------------------------|:------:|
| PCB (shield + breakout) | (b), (e)                | FR4, 2-layer, 1.6 mm thick                                    | 2    |
| Motor                   | (i)                     | High-speed DC coreless motor, 7 mm × 15 mm, 3.7 V, 1 mm shaft | 1    |
| Propeller               | (j)                     | 4-blade propeller with ∅30 mm                                 | 1    |
| Disc magnet             | (k)                     | ∅6 mm, 2.5 mm thick                                           | 1    |
| Plastic ball bearings   | (l)                     | IGUS BB-695-B180-30-ES ∅5x∅13x4mm                             | 2    |
| Carbon rod              | (m)                     | 70 mm long, circular cross-section ∅5 mm × ∅3 mm, 1 m         | 0.07 |
| Carbon rod              | (g)                     | 100 mm long, square cross-section, 4 mm × 3 mm, 1 m           | 0.1  |
| 3D printed parts        | (c), (d), (f), (h), (k) | 3D printed, 49 g of PETG filament, print time 5 h 37 min      | 5    |
| Buck converter          | U1                      | TPS563240DDCR, 3 A output synchronous buck converter          | 1    |
| Potentiometer           | POT1                    | 10 kΩ, CA14                                                   | 1    |
| Turning knob            |   -                     | 5 mm × 18.7 mm, e.g. ACP 14187-NE                             | 1    |
| MOSFET                  | Q1                      | AO3400A, 30 V, N-channel trench MOSFET, SOT-23                | 1    |
| Resistor                | R1, R5, R8, R9          | 10 kΩ, 1%, SMD, 0805                                          | 4    |
| Resistor                | R3                      | 100 Ω, 5%, SMD, 0805                                          | 1    |
| Resistor                | R4                      | 51 kΩ, 1%,                 SMD, 0805                          | 1    |
| Resistor                | R6, R7                  | 4.7 kΩ, 5%, SMD, 0805                                         | 2    |
| Capacitor               | C1, C5, C6, C7          | 0.1 µF, SMD, 0805                                             | 4    |
| Capacitor               | C2, C3                  | 22 µF, 50 V, SMD, 0805                                        | 2    |
| Capacitor               | C4                      | 10 µF, SMD, 0805                                              | 1    |
| Diode                   | D1                      | BZT52C8V2-7-F, Zener diode, SOD123                            | 1    |
| Inductor                | L1                      | 1.5 µH, DR73-1R5-R                                            | 1    |
| Connector (sensor)      | J1                      | JST-XH male, 2.5 mm pitch, 4-pin                              | 1    |
| Connector (motor)       | M1                      | JST-XH male, 2.5 mm pitch, 2-pin                              | 1    |
| Arduino headers         |    -                    | Arduino R3 shield headers, 1×6, 2 pcs 1×8, 1×10, 2.54 mm pitch | 1    |
| Magnetic encoder        | AS1                     | AS5600, 12-bit on-axis magnetic rotary position sensor (Breakout)  | 1    |
| Capacitor               | C1                      | 100 nF, SMD 0805 (Breakout)                                   | 1    |
| Capacitor               | C2                      | 10 nF, SMD 0805 (Breakout)                                    | 1    |
| Jumper cable (sensor)   |    -                    | 4-pin, min. 15 cm                                             | 1    |
| Jumper cable (motor)    |    -                    | Min. 35 cm                                                    | 1    |
| Header (sensor)         |    -                    | JST-XH female, 2.5 mm pitch, 4-pin                            | 1    |
| Header (motor)          |    -                    | JST-XH female, 2.5 mm pitch, 2-pin                            | 1    |
| Terminal                |    -                    | Terminal for connectors SXH-001T-P0.6                         | 6    |
| Screws                  |    -                    | DIN 912, M2x8                                                 | 5    |
| Nuts                    |    -                    | DIN 934, M2                                                   | 1    |


Note that the total cost of the above components and thus of the entire AeroShield is no more than $25 excluding labor, postage and soldering material.

## <a name="pcb"/>PCB
The printed circuit board was also designed in the freeware version of the [DIPTrace](https://diptrace.com/) CAD software. The PCB is two-layer. The DIPTrace PCB layout and circuit schematics can be downloaded [here](https://github.com/automationshield/AutomationShield-Hardware/releases/download/AeroShield-r3.1/AeroShield_electrical_scheme_vR3.1.zip), respectively, while the ready-to-manufacture Gerber files with the NC drilling instructions are available from [here](https://github.com/automationshield/AutomationShield-Hardware/releases/download/AeroShield-r3.1/AeroShield_gerber_files_vR3.1.zip).


The assembled shield is fixed mechanically and electrically to the Arduino board through stackable header pins. The location of the components is also illustrated in the PCB layout below. The pendulum body is attached through 4 pre-drilled holes made in the manufacturing process.  
<p align="center">
<img width="900"  alt="AeroShieldPCB" src="https://github.com/user-attachments/assets/5bc801e7-08ad-434f-bab1-62f1488d4a25" />

<img width="450"  alt="BreakoutPCB" src="https://github.com/user-attachments/assets/cbe7bcb0-df3a-41d1-a57d-97d1c6ac2aa2" />

</p>




# <a name="about"/>About
This shield was designed and created as a bachelor's thesis at the Institute of Automation, Informatization, and Measurement in 2021/2022. The Institute belongs to the Faculty of Mechanical Engineering (FME), Slovak University of Technology in Bratislava.

## <a name="authors"/>Authors
* 3D-model design: Peter Tibenský
* Hardware design: Ján Boldocký, Erik Mikuláš, Denis Skokan, Peter Tibenský, Anna Vargová, Dávid Vereš, Tadeas Vojtko and Gergely Takács
* Software design: Peter Tibenský, Anna Vargová and Gergely Takács
* Wiki documentation: Michal Paučo, Peter Tibenský, Erik Mikuláš and Gergely Takács