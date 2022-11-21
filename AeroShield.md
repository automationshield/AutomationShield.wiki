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

<img src="https://github.com/AnnaVargova/AutomationShield_wiki/blob/master/fig/Aero/AeroShield.png" width="700"> 

<!---  <img align="right" src="https://github.com/AnnaVargova/AutomationShield_wiki/blob/master/fig/Aero/3DAero.png" width="350"> --->

The 3D printed parts — the main body, elbow, motor holder and magnet holder — are available for download as print-ready .stl [files](https://github.com/gergelytakacs/AutomationShield/files/8824121/AeroShield_readyToPrint.zip). 






 
# <a name="api"/>Application programming interface
## <a name="io"/>C/C++ API
The application programming interface (API) serving the device is written in C/C++ and is integrated into the open-source [AutomationShield Arduino library](https://github.com/gergelytakacs/AutomationShield). This library includes header files for all available devices from the AutomationShield family. The `AeroShield.h` header file contains the forward declaration of the `AeroClass` for hardware interface methods. An `AeroShield` object is initialized from within this header. After including the header, the system can be simply started by calling the<br/> 
`AeroShield.begin();`<br/>
method launching the I2C interface and starting the magnetic encoder itself. This method also provides information about the sensor's functionality by detecting the magnet and printing to the serial port whether the magnet can be sensed or not. 
After initializing the shield, the calibration procedure is called by <br/>
`AeroShield.calibrate();`<br/>
which reads the minimal and maximal angle of the pendulum and maps these values correspondingly to percentages (0-100%) or degrees (0-360°). After calibration, the minimal angle value is stored in the form of a global variable `startAngle` for later use.

### Output
The angular displacement of the pendulum is read by <br/>
`y=AeroShield.sensorRead();` returning the raw angle reading, which is then mapped to an angle value in the range of 0-360°.<br/>
The current drawn by the motor is read by <br/>
`y=AeroShield.readCurrent();` which provides an averaged current reading in the form of a floating point number.

### Input
By supplying the input `u` in the range of 0-100% to the <br/>
`AeroShield.actuatorWrite(u);` method, the user can control the speed of the motor. This method also constrains the output value to avoid overflow and maps the input to an 8-bit PWM integer. The output of this method is then sent to the Arduino pin D5, which is used to deliver the PWM signal to the PCB circuitry.

Finally, a reference angle set by the user is acquired from the potentiometer by calling <br/>
`r=AeroShield.referenceRead();` which returns the position of the potentiometer runner as a floating point scaled to 0-100%.

<img src="ttps://user-images.githubusercontent.com/92367957/171638842-b0134654-f1c3-43b4-a338-6470c7ce974f.png" width="600"> 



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

All necessary functions of the AeroShield are built into separate blocks available for use through the [Simulink Library](https://github.com/gergelytakacs/AutomationShield/blob/master/simulink/AeroLibrary.slx) (see figure below) and may be combined with all the other available blocks to create feedback control applications.

The Simulink API custom library retains the naming convention and features for individual input and output blocks (`Reference Read`, `Actuator Write` and `Angle Read`) and a comprehensive block representing the entire device is also available ('AeroShield').

<img src="https://user-images.githubusercontent.com/92367957/171639001-bba37b57-6afa-4d0d-bcef-b3ea8200cc1c.png" width="700"> 

In direct contrast with the way MATLAB handles Arduinos, the block scheme in [Simulink](https://www.mathworks.com/downloads/) is transcribed into C/C++, then compiled to machine code and uploaded to the microcontroller unit (MCU). In other words, code is run directly on the microcontroller. Simulink not only transcribes the block schemes for hardware, it also maintains the connection between the development computer and MCU. This way controllers can be fine-tuned in a live session, or data may be displayed and logged conveniently.

# <a name="examples"/>Examples

## <a name="control"/>Feedback control
As a start, you may want to experiment with a closed-loop control of the pendulum position by the proportional–integral–derivative controller (PID) algorithm.

The implementation of PID control in C/C++ is demonstrated by an [example](https://github.com/gergelytakacs/AutomationShield/tree/master/examples/AeroShield/AeroShield_PID), which makes use of the interrupt-driven sampling subsystem of the AutomationShield library, and also its built-in input-saturated absolute-form PID method with integral windup handling by clamping. The progress of the experiments can be followed in real time through the Serial Plotter of the Arduino IDE or logged in MATLAB.

<img src="https://user-images.githubusercontent.com/92367957/171639090-781734d4-438f-466d-b430-7e3adf701234.png" width="880">

The same experiment can be conveniently launched from the MATLAB API as well, see the [worked example](https://github.com/gergelytakacs/AutomationShield/tree/master/matlab/examples/AeroShield/AeroShield_PID). Sampling and computing the control decision is performed by the PC, while the Arduino only acts as an I/O interface. The response shown in the figure below demonstrates that a consistent closed-loop behavior is expected even when resorting to MATLAB script.

<img src="https://user-images.githubusercontent.com/92367957/171639180-b17c29bc-edc4-48cf-8228-c28b855f9c2e.png" width="650">

The same feedback control loop can be built even easier using the Simulink API. Shown below is the full [block scheme](https://github.com/gergelytakacs/AutomationShield/tree/master/simulink/examples/AeroShield/AeroShield_PID) for discrete saturated PID control of the process. You only need to select the 'AeroShield' block from the API library to implement the input/output of the hardware and the 'Reference read' block to choose between manual or automatc trajectory. Other blocks, such as the 'Discrete PID Controller', can be readily selected from the Simulink's default library.

<img src="https://user-images.githubusercontent.com/92367957/171639290-d30a36b3-cd82-4ed0-8f8b-772fb00eef3c.png" width="700">

After selecting the External mode, the block scheme is transcribed into C/C++ code, which is then compiled to AVR-specific machine code and downloaded to the MCU. The application runs stand-alone on the MCU while providing basic interaction with the host PC. You may use switches, sliders and knobs to select reference levels and inspect the response live using a 'Scope'.

<img src="https://user-images.githubusercontent.com/92367957/171639370-39933777-311f-4904-90c6-7de18f0c332f.png" width="700">

Note that the provided MATLAB and Simulink APIs enable to exploit full high-level mathematic power of MATLAB in order to create and test more complex estimation and control algorithms. 


## <a name="identification"/>System identification

AeroShield represents a single-input single-output (SISO) system, where the manipulated input is the voltage of the motor, $u(t)$, which translates into the lift force generated by the propeller, $T(t)$, while the controlled variable is the angular deflection of the pendulum, $\theta$, which is measured by the rotary sensor. The mechanical part of the system\textquotesingle{s} dynamics can be described by the following ODE:
\begin{equation}
\label{eq:ident1}
ml^2\ddot{\theta}(t) = -mgl\sin\theta(t) - b\dot{\theta}(t) + lT(t),
\end{equation}
where $m$ and $l$ denote the pendulum\textquotesingle{s} mass and length, respectively, $g$ denotes the gravitational acceleration, and $b$ is the coefficient of viscous damping in the rotary bearing joint. The ODE \eqref{eq:ident1} can be easily transformed into a state-space representation:
\begin{subequations}
\label{eq:ident2}
\begin{align}
\dot{x}_1(t) &= x_2(t),\label{eq:ident2a}\\
\dot{x}_2(t) &= -\frac{g}{l}\sin x_1(t) - \frac{b}{l}x_2(t) + \frac{K}{ml}u(t),\label{eq:ident2b}
\end{align}
\end{subequations}
with $x_1(t)=\theta(t)$ and $x_2(t)=\dot{\theta}(t)$. Note that we assumed a linear approximation of the correlation between the motor voltage $u(t)$ and the lift force $T(t)$ via a thrust coefficient $K$, c.f. \cite{Enikov2012}. 

The nonlinear state-space model \eqref{eq:ident2} can be expressed as a MATLAB ODE function, which can be then used within a grey-box identification procedure. One may also choose to linearize it at a desired angle to derive a linear state-space model which is omitted here for brevity.
%The ODE model of the system is implemented in \code{AeroShield_ODE.m} as a part of the API.

The worked example \code{AeroShield_Ident_Greybox.m} takes the experimental data and searches for the unknown parameters of the first-principle model \eqref{eq:ident2}. First, an initial guess of the system model is created based on assumed parameter values and model structure. The input-output data for system identification were obtained by applying an amplitude-modulated pseudo-random binary sequence (APRBS) excitation signal. The unknown parameters are then found by a grey-box estimation procedure utilizing an appropriate search method implemented in MATLAB\textquotesingle{s} System Identification Toolbox. The resulting models provide a very good match to the measured data (from 63\% to 80\% fit) as indicated in Fig.~\ref{fig:comparison}. The estimated parameters and their units are listed in Tab.~\ref{tab:parameters}.

Note that in terms of modelling and system identification, it is also possible to take into account the current draw of the motor. Although the hardware enables it, we did not exploit the current measurement in the model itself in order to keep it SISO and the identification procedure as simple as possible. Needless to say, we are also open to any contribution in terms of a more accurate model and more complex system identification examples.

# <a name="hardware"/>Detailed hardware description
The AeroShield is an open hardware product, you are free to make your own device. If you come up with improvements, please let us know so we can improve our design as well. The discussion below should help you to improvise a similar setup for experimentation on a breadboard or perforation board. You may even order a professionally made PCB by a PCB fabrication service.

## <a name="circuit"/>Circuit design
The circuit schematics has been designed in the Freeware version of the [DIPTrace](https://diptrace.com/) CAD software. You may download the circuit schematics of the AeroShield from [here](https://github.com/cenculis/Bakalarka/files/8740608/Scheme_AeroShield.zip).

<img src="https://user-images.githubusercontent.com/92367957/171639482-76d44b0d-d292-423b-b7ea-9a3373c14964.png" width="1000">
<img src="https://user-images.githubusercontent.com/92367957/171639491-3f31cbec-a0a8-47e6-ab4e-c3e83c8130a2.png" width="500">

The motor **M1** is powered by an N-channel MOSFET **Q1**, and driven by the D5 PWM capable microcontroller pin through an 100Ω current limiting resistor **R8**. Floating states are handled by a 10 kΩ pull-down resistor **R9**, while a diode **D1** ensures back electromotive-force (EMF) protection. A motor is connected to the connector **M1**. Since the motor requires 12 V and more current than the USB-powered Arduino can handle, a separate wall adapter power supply is required to operate the device. 

The operating voltage of the motor is 4,7 V, so a buck-down converter **U1** steps-down the voltage, using custom made resistors **R1/2/3**, capacitors **C1/2** and coil **L1** layout. 

Microchip **U2** is responsible for meassuring the current drawn by the motor. It is done so, by comparing the voltage drop across the shunt resistor **R4**. On the output of the current monitor there is a 10 kΩ pull-down resistor **R5**. On both V+ and VIN+ there are a filter capacitors **C3/4**.

The angle encoder is integrated to custom made breakout board, with two capacitors **C1/2**, and is connected to the I2C bus connectors of the Arduino (SDA,SCL) with a connector **J1/2**. Angle is read by hall sensor AS5600 **U3** which also needs two 4.7 kΩ pull-up resistors **R6/7** on the I2C connections. 

Last but not least, the potentiometer **POT1** runner is attached to the A3 ADC capable pin of the board.

## <a name="parts"/>Parts
To make an AeroShield either on a PCB or on a breadboard you will need the following parts or their similar equivalents:

| part      | name                | Type/Value/Note          | PCS   |
|---------- |-------------------- |--------------------------|-------|
| C1-4 +2   | Capacitor           | SMD, sot23               | 6     |
| D1        | Diod                | 1N400IG                  | 1     | 
| J1        | FFC connector       | FFC 4pin                 | 2     | 
| L1        | Coil                | IND1210                  | 1     | 
| M1        | Motor connector     | JST-XH 2,54              | 1     |  
| M1        | Motor               | Howellp 7x20mm Motor     | 1     | 
| POT1      | Potentiometer       | CA14                     | 1     | 
| Q1        | Mosfet              | pmv45en2                 | 1     | 
| R1-9      | Resistor            | SMD, sot23               | 9     |  
| U1        | Buck converter      | TPS56339                 | 1     |  
| U2        | Shunt monitor       | INA169/NA                | 1     | 
| U3        | Hall sensor         | AS5600                   | 1     |
| -         | 3D Printed parts    | Body, connectors         | 4     |
| -         | Ball bearings       | BB-694-B180-30-ES IGUS   | 2     |
| -         | FFC cables          | 4 pin, min. length 15cm  | 1     |
| -         | Motor cables        | min. length 35cm         | 1     | 
| -         | Bolts               | 4x M3x40 4x M4x15        | 8     | 
| -         | Carbone tubes       | 2x10cm Øint: 4mm         | 2     | 
| -         | PCB shield          | JLCPCB                   | 1     |   
| -         | PCB brakout         | JLCPCB                   | 1     | 
| -         | Nuts                | M4                       | 4     |

Note that the total cost of the above components and thus of the entire AeroShield is no more than $25 excluding labor, postage and soldering material.

## <a name="pcb"/>PCB
The printed circuit board has been designed in the Freeware version of the [DIPTrace](https://diptrace.com/) CAD software. The PCB is two-layer. The DIPTrace PCB layout and circuit schematics can be downloaded [here](https://github.com/gergelytakacs/AutomationShield/files/8824259/Scheme_AeroShield.zip), respectively, while the ready-to-manufacture Gerber files with the NC drilling instructions are available from [here](https://github.com/gergelytakacs/AutomationShield/files/8824254/PCB_AeroShield_gerber.zip).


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