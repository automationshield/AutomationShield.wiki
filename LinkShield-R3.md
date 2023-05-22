#### Contents 
[Introduction](#intro)<br/>
[Application programming interface](#api)<br/>
[Examples](#examples)<br/>
&nbsp;&nbsp;&nbsp;[System identification](#ident)<br/>
&nbsp;&nbsp;&nbsp;[Feedback control](#control)<br/>
[Detailed hardware description](#hardware)<br/>
&nbsp;&nbsp;&nbsp;[Circuit design](#circuit)<br/>
&nbsp;&nbsp;&nbsp;[Parts](#parts)<br/>
&nbsp;&nbsp;&nbsp;[PCB](#pcb)<br/>
[About](#about)<br/>
&nbsp;&nbsp;[Authors](#authors)<br/>

[LinkShield R1](https://github.com/gergelytakacs/AutomationShield/wiki/LinkShield)

# <a name="intro"/>Introduction
The LinkShield belongs to the family of control engineering education devices for Arduino that form a part of the [AutomationShield](https://www.automationshield.com) project. The basic design of LinkShield consists of a vertically placed motor connected to a horizontal flexible cantilever beam to simulate the vibration response of dynamic systems in motion—such as high-speed slender flexible robotic manipulator arms. The goal is to attenuate the vibrations of the beam measured by an FlexSensor taped on it, thus creating a simple single-input single-output (SISO) feedback loop. The user may also set the reference angle of the servo manually—using a potentiometer.


<!-- new foto -->

# <a name="api"/>Application programming interface
The basic application programming interface (API) serving the device is written in C/C++ and is integrated into the open-source [AutomationShield Arduino library](https://github.com/gergelytakacs/AutomationShield). This library contains hardware drivers and sample exercises for control systems engineering education. All functionality associated with the LinkShield is included in the `LinkShield.h` header, which contains the `LinkClass` class that is constructed by default as the `LinkShield` object. The functions specific to this shield mostly perform input/output peripheral communication.

The summary of basic functions and the illustration below should get you started quickly:
* Output (sensor):  `LinkShield.servoPotRead();`
* Output (motor):   `LinkShield.flexRead();`
* Input (actuator): `LinkShield.actuatorWrite();`

<!-- new foto -->

Before you begin an experiment you must initialize the hardware by calling

`LinkShield.begin();`

which initializes serial comunication and reference voltage for analog-digital converter (ADC) to maintain both 3.3V system compatibility and analog resolution. Finally, the FLexSensor can be optionally calibrated by running the `calibrate()` method to remove sensor bias in the zero bend state.

The FlexSensor can be read at any time instant by calling 

`float y1 = LinkShield.flexRead();`

which returns a floating-point number providing bend value <img src="http://latex.codecogs.com/gif.latex?y(k)=\alpha(k)" border="0"/>
in radians.

The motor shaft position can be read at also any time instant by calling

`float y1 = LinkShield.servoPotRead();`

which returns floating-point number providing shaft angle <img src="http://latex.codecogs.com/gif.latex?y(k)=\theta(k)" border="0"/>
also in radians.







