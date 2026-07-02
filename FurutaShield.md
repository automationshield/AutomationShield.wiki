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

## Mechanical Assembly

The FurutaShield is based on an Arduino-compatible development board with a standard R3 pinout. The main structure consists of a custom PCB (b), on which the 3D-printed main body (c) is mounted. This body supports the stepper motor (d).

The pendulum mechanism consists of two carbon-fiber rods:

- the horizontal rod (i),
- the vertical pendulum rod (k).

These rods are connected by a 3D-printed elbow (j). The horizontal arm is coupled to the motor shaft through a second 3D-printed elbow (e), which uses two bearings to support the horizontal carbon-fiber rod.

The magnetic encoder breakout board (g), together with its 3D-printed cover (f), is mounted on the motor-side elbow and is used for position measurement. At the end of the horizontal carbon-fiber rod, a 3D-printed magnet holder (e1) contains the magnet used for measuring the arm position.

A 3D-printed component (l) is mounted at the end of the vertical pendulum rod and holds an additional mass (m). In this prototype, the additional mass is an M8 heat-set insert. This makes the pendulum easier to modify and tune for different experiments.

In this version, the vertical pendulum can rotate freely. The horizontal arm is constrained by the length of the sensor cable.

<p align="center">
<img width="600"  alt="FurutaShield_rev" src="https://github.com/user-attachments/assets/d409f993-597e-4566-a9c1-612527b18da7" />
</p>

A printable soldering reference sheet is available for download:
[FurutaShield_soldering_sheet.pdf](https://github.com/user-attachments/files/28654014/FurutaShield_soldering_sheet.pdf)


Feel free to print this file and use it as a checklist when preparing the components or while soldering the FurutaShield PCB and the magnetic encoder breakout board. The sheet contains the component values for the top side of the main PCB, as well as the required CW solder jumper configuration and AS1 orientation for the breakout board.

> **Note:** The small trimmer potentiometer marked as `R1` is used to set the DRV8825 motor current limit. It is not used for changing the arm reference position.
>
> The current limit can be adjusted by measuring the DRV8825 reference voltage `VREF` and using the following relation:
>
> `Current limit = VREF × 2`
>
> or equivalently:
>
> `VREF = Current limit / 2`
>
> For example, for a motor phase current limit of 1 A, the reference voltage should be set to:
>
> `VREF = 1 A / 2 = 0.5 V`
>
> The voltage should be measured between `GND` and the `VREF` point of the trimmer potentiometer. On this PCB, the `VREF` point corresponds to the trimmer terminal oriented toward the center of the board. Do not use the current shown by the power supply as the motor phase current, since it does not correspond directly to the coil current.

The 3D printed parts — the main body, elbows, mass holder — are available for download as print-ready .stl 
[files](https://github.com/user-attachments/files/28520879/FurutaShield_STL.zip).

> **Important:** Before running any control example, perform the self-test described in the [Self-test before the first run](#self-test-before-the-first-run) section. This verifies the pendulum sensor direction and the motor phase connection.

 
# <a name="api"/>Application programming interface
## <a name="io"/>C/C++ API
The application programming interface (API) serving the device is written in C/C++ and is integrated into the open-source [AutomationShield Arduino library](https://github.com/automationshield/automationshield). This library includes header files for all available devices from the AutomationShield family. The `FurutaShield.h` header file contains the forward declaration of the `FurutaShield` for hardware interface methods. An `FurutaShield` object is initialized from within this header. After including the header, the system can be started by calling the

`FurutaShield.begin(int microstep = 32);`

method. This method sets the analog reference to external, so the 3.3 V rail connected to the reference pin acts as the maximum voltage for the 10-bit built-in ADC, ensuring compatibility with non-AVR boards. It also initializes the Wire library for the I<sup>2</sup>C bus functionality required by the sensor.

In addition, the method configures the stepper motor microstepping. The default value is 32, meaning that each full motor step is divided into 32 smaller microsteps. This increases the angular resolution and enables smoother motion. The available microstepping values are listed in the following table:


| Function argument | Microstepping mode |
|:---:|:---:|
| `1` | Full step |
| `2` | 1/2 step |
| `4` | 1/4 step |
| `8` | 1/8 step |
| `16` | 1/16 step |
| `32` | 1/32 step |

The initialization also triggers the calibration routine:

`FurutaShield.calibrate();`

During calibration, the current pendulum sensor reading is stored as the reference value corresponding to the stable downward equilibrium position. This reference is then used to express subsequent pendulum angle measurements relative to the desired coordinate system, where the upright position corresponds to the zero angle. Similarly, for the arm, the zero reference is stored at its initial position, since no end-stop sensors are used to detect its mechanical limits.

For successful stabilization of the pendulum in the upright position, make sure that the pendulum remains stationary in the downward position during the entire system initialization stage.

The angular positions of both the rotary arm and the pendulum can be retrieved with:  

`Y = FurutaShield.sensorRead();`

This function returns a two-element vector: the first value corresponds to the angular position of the arm, while the second provides the pendulum angle.  
The arm position is estimated internally by counting motor steps generated by the microcontroller, which are continuously converted into angular displacement.  
The pendulum angle, on the other hand, is obtained directly from the magnetic encoder via I<sup>2</sup>C interface, ensuring precise and robust measurement.  

To apply the computed control input `u` to the actuator, the following command is used:  

`FurutaShield.actuatorWrite(u);` 

Here, \(u\) represents the angular acceleration of the stepper motor shaft.  
Inside the function, the instantaneous motor speed is updated by combining the previously applied speed with the newly computed acceleration according to $\omega_{k+1} = \omega_{k} + u T_{\mathrm{s}}$ , where $\omega\$ denotes the motor speed and $T_s$ is the sampling period.  
This internally computed speed is then used to generate step pulses for the motor, ensuring that the commanded acceleration is translated into the appropriate actuator motion.  

Since the primary objective is to stabilize the pendulum in the upright position, the user can call  

`u = FurutaShield.swingUp();`

This function provides a built-in swing-up controller, eliminating the need to implement such logic manually.  
It drives the pendulum from the downward position toward the upright equilibrium, after which the control can be switched to the stabilization algorithm.  

Once the pendulum is balanced, it is also possible to adjust the reference position of the rotary arm manually. The shield includes a large through-hole potentiometer intended for user adjustment. Its current setting can be read by

`r = FurutaShield.referenceRead();`

Here, a value of 50% corresponds to the arm zero reference angle, while values below or above 50% shift the reference point accordingly.

Make sure to use the large through-hole potentiometer for this adjustment. The small trimmer potentiometer marked as `R1`, which can only be adjusted with a screwdriver, is not intended for setting the arm reference during normal operation.


## <a name="simulink"/>Simulink API

Using Simulink to control the FurutaShield can be more intuitive than programming in C/C++, thanks to the visual representation of closed-loop experiments. This requires installing the Simulink Support Package for Arduino Hardware, which supplies blocks interfacing with the core hardware functionality.

To control the FurutaShield from MATLAB/Simulink, we provide a set of built-in blocks. Users can either build the model from separate blocks `Actuator Write`, `Sensor Read` and `Reference Read` or exploit a single block, `FurutaShield`, interfacing the entire device.

<img src="https://github.com/user-attachments/assets/65dcb149-e1e9-435d-b6e6-47e4c71f52cc" alt="BreakBoard" width="800">






# <a name="examples"/>Examples


## Self-test before the first run


Before running any control example with the FurutaShield, it is strongly recommended to perform the self-test. The self-test allows the user to check the pendulum sensor direction and the stepper motor direction before closing the feedback loop.

During the self-test, the user can choose whether to test the sensor or the motor.

#### Sensor test

During the sensor test, the motor remains disabled. Move the pendulum manually in the counter-clockwise direction and observe the measured pendulum angle in the Serial Monitor.

When the pendulum moves toward the upright position, the measured angle should approach zero. After crossing the upright position, the angle should continue to negative values.

If the angle changes in the opposite direction, the AS5600 breakout board is most likely configured with the wrong rotation direction. In this case, check whether the middle unmarked solder jumper pad on the breakout board is soldered to the pad marked `CW`.

#### Motor test

During the motor test, it is recommended to remove the complete rotary arm from the motor shaft for safety.

At the beginning of the test, the motor shaft should rotate counter-clockwise when viewed from above. It should then reverse direction and rotate clockwise.

If the motor rotates in the opposite direction, the motor phases are most likely connected incorrectly. This can usually be fixed by swapping the wires of one motor phase only, either `A+` with `A-`, or `B+` with `B-`. Do not swap both phases at the same time, since this would keep the rotation direction unchanged.

## <a name="control"/>Feedback control

## Feedback control

The following examples demonstrate feedback control of the FurutaShield using model predictive control. The experiments were implemented in the Arduino IDE using the C/C++ API of the AutomationShield library. The real-time execution is handled by the interrupt-driven sampling subsystem, which periodically reads the sensors, computes the control action, and updates the stepper motor command.

The control task consists of stabilizing the rotary inverted pendulum in its unstable upright equilibrium. Since the pendulum naturally rests in the downward position, the experiment first uses the built-in swing-up controller. After the pendulum reaches the neighborhood of the upright position, the controller is switched to the stabilizing MPC algorithm.

Two MPC-based examples are available. The explicit MPC example uses a control law precomputed offline and stored directly on the microcontroller. This allows very fast online evaluation, since no optimization problem has to be solved during real-time operation. The implicit MPC example solves the quadratic programming problem online at each sampling instant using the `qpOASES` solver. This approach is computationally more demanding, but provides greater flexibility.

Both implementations are based on the discrete-time linear model of the Furuta pendulum obtained by linearizing the nonlinear model around the upright equilibrium. The controller uses the measured arm and pendulum angles and computes the angular acceleration command for the stepper motor. The command is then applied through the standard FurutaShield actuator interface.

The arm reference can be adjusted manually using the large through-hole potentiometer on the shield. This allows the user to slightly shift the desired rotary arm position while the pendulum remains balanced.

The figure below shows the result of the real-time MPC experiment. The pendulum is swung up from the stable downward position and then stabilized in the upright position using the MPC controller.

<img width="100%"  alt="MPC_priebehy" src="https://github.com/user-attachments/assets/38ce90a7-7ba3-41cf-8ed5-19bc252e9c86" />

## <a name="identification"/>System identification
The nonlinear equations of motion of the rotary inverted pendulum, derived via the Euler–Lagrange equations, are:

$$
\begin{aligned}
\tau &=& \left( I_0 + m_1 \left( L_0^2 + l_1^2 \sin^2 \theta_1 \right) \right) \ddot{\theta}_0 + m_1 l_1 L_0 \ddot{\theta}_1 \cos\theta_1 + m_1 l_1^2 \dot{\theta}_1 \dot{\theta}_0 \sin(2\theta_1) - m_1 l_1 L_0 \dot{\theta}_1^2 \sin\theta_1
\end{aligned}
$$

$$
\begin{aligned}
-b_1 \dot\theta_1 &=& m_1 l_1 L_0 \ddot{\theta}_0 \cos\theta_1 + \left( I_1 + m_1 l_1^2 \right) \ddot{\theta}_1 - m_1 l_1^2 \dot{\theta}_0^2 \sin\theta_1 \cos\theta_1 - m_1 g l_1 \sin\theta_1
\end{aligned}
$$



where $m_{1}$ denotes the pendulum mass, $l_{1}$ is the distance from the pivot to the pendulum’s center of mass, $L_{0}$ is the total arm length, $I_{0}$ and $I_{1}$ are the moments of inertia of the arm and the pendulum, respectively, $\tau$ is the input torque applied to the arm, and $b_{1}$ is the viscous damping coefficient acting on the pendulum.

By defining the state vector
$\mathbf{x}=\left[x_1,x_2,x_3,x_4\right]^{\mathrm{T}}=[\theta_0,\dot{\theta}_0,\theta_1,\dot{\theta}_1]^{\mathrm{T}}$,
and assuming that only $\theta_0$ and $\theta_1$ (the angular positions of the arm and the pendulum) are measured, the nonlinear equations of motion can be rewritten in state-space form:

$$
 \begin{align} \begin{bmatrix} 
 \dot{x}_1 \\ 
 \dot{x}_2 \\ 
 \dot{x}_3 \\ 
 \dot{x}_4 \\
 \end{bmatrix} 
 &=&
 \begin{bmatrix*}[l]
 x_2 \\ \dfrac{\tau - m_1 l_1 \left( \dot{x}_4 L_0 \cos x_3 + x_2 x_4 l_1 \sin(2x_3) - x_4^2 L_0 \sin x_3 \right)} 
    {I_0 + m_1 \left( L_0^2 + l_1^2 \sin^2 x_3 \right)} \approx u\\ 
 x_4 \\ 
 \dfrac{ -b_1 x_4 - m_1 l_1 \left( \dot{x}_2 L_0 \cos x_3 - x_2^2 l_1 \sin x_3 \cos x_3 - g \sin x_3 \right)} {I_1 + m_1 l_1^2} 
 \end{bmatrix*}\\ 
 \begin{bmatrix} 
y_1 \\ 
y_2 
 \end{bmatrix} 
 &=& 
 \begin{bmatrix} 
 x_1 \\ 
 x_3 
 \end{bmatrix}.
 \end{align}
$$



The second entry on the right-hand side is simplified to $u$, implying that the manipulated input is the arm angular acceleration under an ideal stepper-motor actuator assumption.

Let us now linearize non-linear state-space model around the desired unstable equilibrium configuration of the system, leading to:
  
$$
\begin{align}
\dot{\mathbf{x}}
&=
\begin{bmatrix}
0 & 1 &\mkern35mu 0 & \mkern35mu 0 \\
0 & 0 &\mkern35mu 0 & \mkern35mu 0 \\
0 & 0 &\mkern35mu 0 & \mkern35mu 1 \\
0 & 0 & \dfrac{g l_1 m_1}{m_1 l_1^2 + I_1} & \dfrac{-b_1}{m_1 l_1^2 + I_1}
\end{bmatrix}
\mathbf{x}
+
\begin{bmatrix}
\mkern35mu 0 \\ 
\mkern35mu 1 \\ 
\mkern35mu 0 \\ 
-\dfrac{L_0 l_1 m_1}{m_1 l_1^2 + I_1}
\end{bmatrix}u,
\\
\mathbf{y}
&=
\begin{bmatrix}
1 & 0 & 0 & 0 \\
0 & 0 & 1 & 0
\end{bmatrix}
\mathbf{x}.
\end{align}
$$


The linearized continuous-time model is converted to discrete time using MATLAB’s `c2d` function, with the parameter values listed in table below.

| Parameter                    |Value|
|------------------------------|-----|
|Mass of the pendulum ( $m_1$ )|$6.3\mkern6mu g$|
|Length of the pendulum ($l_1$)|$124.2\mkern6mu mm$|
|Length of the arm ($L_0$)|$99.5\mkern6mu mm$|
|Damping coefficient ($b_1$)|$4.26 \cdot 10^{−4}\mkern6mu N\cdot m\cdot s^{-1}$|
|Gravitational acceleration ($g$)|$9.81\mkern6mu m\cdot s^{-1} $|
|Inertia of the pendulum ($I_1$)|$0.0293\mkern6mu kg\cdot m^2 $|

The ready-to-run example \code{FurutaShield\_Graybox.m}loads experimental data together with initial parameter estimates and updates these parameters to construct a grey-box model of the system. Identification data are taken from the swing-up phase to excite a wide operating range and expose the system’s nonlinearities. The grey-box identification is carried out in MATLAB’s System Identification Toolbox using an appropriate search method. To this end, we use the nonlinear ODEs as the model structure. The resulting model matches the experimental data closely, achieving fits of 94.6\% for ($y_1$) and 90.6\% for ($y_2$).

<img width="616" height="354" alt="Greybox" src="https://github.com/user-attachments/assets/41536eb1-beb9-4c07-866c-74ec9a02f0c1" />


<figure id="fig:comparison">
<div class="center">
<embed src="figures/Grey_box.pdf" />
</div>
<figcaption>Simulated response comparison of grey-box models – nonlinear
state-space model (orange) – with experimental data (blue).</figcaption>
</figure>



# <a name="hardware"/>Detailed hardware description


## <a name="circuit"/>Circuit design

It is necessary to power the stepper motor from an external 9 V supply. The stepper motor is driven by a DRV8825 driver, while the microcontroller provides the STEP and DIR pulses to the driver. The PCB carries two 10 kΩ potentiometers: the first sets the driver’s current limit, which depend on type of the stepper motor, and the second (with a small plastic shaft) allows the user to adjust the arm reference during experiments. The PCB also includes a small status LED that indicates a correct connection between the microcontroller and the device. The electronic schematics was designed in the free version of [DIPTrace](https://diptrace.com/). You may download the circuit schematics of the FurutaShield from 
[here](https://github.com/user-attachments/files/24471734/FurutaShield_Scheme.zip).


![PCB_FurutaPendulum_Scheme](https://github.com/user-attachments/assets/e5c7287c-70c6-4280-8e61-a298ba1858db)



## <a name="parts"/>Parts
To make an FurutaShield either on a PCB or on a breadboard you will need the following parts or their similar equivalents:

| Part      | Name                | Type/Value/Note                                                                 | PCS   |
|---------- |:--------------------: |----------------------------------------------------------------------------------|:-------:|
| PCB (shield + breakout)  | (b),(g)                 | FR4, 2 layer, 1.6 mm thick                                | 1     |
| Motor     | (d), M              | NEMA 17 stepper, 1.8 deg, 42×42×23 mm, 21×Ø5 mm shaft                            | 1     |
| Magnetic encoder | (g)          | AS5600, 12-bit on-axis magnetic rotary position sensor                           | 1     |
| Magnetic disc | -               | ∅6mm, 2.5mm thick                                                                | 1     |
| Plastic ball bearings | (h)     | IGUS BB-695-B180-30-ES ∅5x∅13x4mm                                                | 2     |
| Carbon rod | (i)                | 100 mm long, circular cross-section Ø5 mm × Ø3 mm, stock length 1 m              | 0.1   |
| Carbon rod | (k)                | 120 mm long, circular cross-section Ø5 mm × Ø3 mm, stock length 1 m              | 0.12  |
| 3D printed parts | (c),(e),(e1),(j),(l) | PETG print, 49 g filament, print time 6 h 28 min                         | 5     |
| Motor driver | U1                | 2.5 A bipolar stepper motor driver, DRV8825PWP (A 595-DRV8825PWP)                | 1     |
| Potentiometer | POT1             | 10 kΩ, CA14                                                                      | 1     |
| Turning knob | -                 | 5 mm × 18.7 mm, e.g. ACP 14187-NE                                                | 1     |
| Potentiometer | R1             | 10 kΩ,  SMD, 3305SMD-10K                                                           | 1     |
| Resistor   | R2,R3              | 100 mΩ, 1%, SMD 0805                                                              | 3     |
| Resistor   | R4                 | 1.5 kΩ, 5%, SMD 0805                                                              | 1     |
| Resistor   | R5                 | 10 kΩ, 5%, SMD 0805                                                               | 2     |
| Resistor   | R6,R7              | 4.7 kΩ, 5%, SMD 0805                                                               | 1     |
| Resistor   | R8                 | 100 Ω, 1%, SMD 0805                                                               | 1     |
| Capacitor  | C1                 | 4.7 µF, SMD 0805                                                                  | 1     |
| Capacitor  | C2,C3,C5           | 0.1 µF, 50 V, SMD 0805                                                            | 3     |
| Capacitor  | C4                 | 10 nF, SMD 0805                                                                   | 1     |
| Capacitor  | C6                 | 0.47 µF, SMD 0805                                                                 | 1     |
| Capacitor  | C7                 | 100 µF, THT, 11 × Ø5 mm                                                           | 1     |
| Diode      | D1                 | 1N4001 (DO-214), 50 V, 1 A                                                        | 1     |
| Connector  | J1,M1              | JST-XH male, 2.54 mm pitch, 4-pin                                                 | 2     |
| Arduino headers | -             | Arduino R3 shield headers, 1×6, 2 pcs 1×8, 1×10, 2.54 mm pitch                        | 1     |
| Magnetic encoder| AS1           | AS5600, 12-bit on-axis magnetic rotary position sensor   (Breakout)               | 1     |
| Capacitor  | C1                 | 100 nF, SMD 0805                                         (Breakout)               | 1     |
| Capacitor  | C2                 | 10 nF, SMD 0805                                          (Breakout)               | 1     |
| Jumper cable (sensor) | -       | 4-pin, min. 25 cm                                                                 | 1     |
| Jumper cable (motor)  | -       | 4-pin, min. 10 cm                                                                 | 1     |
| Header     | -                  | JST-XH female, 2.54 mm pitch                                                      | 2     |
| Screws     | -                  | DIN 912:  M3×8,                                                                   | 5     |
| Screws     | -                  | DIN 912:  M3×15,                                                                  | 1     |
| Screws     | -                  | DIN 912:  M3×25,                                                                  | 4     |
| Heat Insert| -                  | BN 1052, M3                                                                       | 6     |
| Heat Insert| (m)                | BN 1052, M8                                                                       | 1     |



Note that the total cost of the above components and thus of the entire FurutaShield is no more than $40 excluding labor, postage and soldering material.

## <a name="pcb"/>PCB
The printed circuit board was also designed in the freeware version of the [DIPTrace](https://diptrace.com/) CAD software. The PCB is two-layer. The DIPTrace PCB layout can be downloaded [here](https://github.com/user-attachments/files/28521377/FurutaShield_PCB.zip), respectively, while the ready-to-manufacture Gerber files with the NC drilling instructions are available from [here](https://github.com/user-attachments/files/28521411/FurutaShield_gerber.zip).

<img src="https://github.com/user-attachments/assets/892a8a11-ef0c-422a-9b8b-f36fec8a08d8" alt="BreakBoard" width="900">

<img src="https://github.com/user-attachments/assets/cdcdbe85-5b66-42f2-bbee-8ed38f379583" alt="BreakBoard" width="400">

# <a name="about"/>About
This shield was designed and created as a master's thesis at the Institute of Automation, Informatization, and Measurement. The Institute belongs to the Faculty of Mechanical Engineering (FME), Slovak University of Technology in Bratislava in 2024/2025.

## <a name="authors"/>Authors
* 3D-model design: Ján Suchý
* Hardware design: Michal Paučo, Ján Suchý
* Software design: Michal Paučo

