<p align="center">
<img width="700" height="148" alt="header" src="https://github.com/user-attachments/assets/1c4a0309-165b-4e63-8a8c-799450027057" />
</p>
AutomationShield is an open-source hardware and software initiative focused on creating tools for control engineering and mechatronics education.

The core of the project are reference designs of extension modules for the popular Arduino microcontroller prototyping boards, which are implementing feedback control experiments to teach control systems engineering and mechatronics. These hardware extensions—known in the Arduino world as shields—are then in essence experimental systems on a single printed circuit board (PCB). 

<p align="center">
<img width="700" height="214" alt="AS_Illustration" src="https://github.com/user-attachments/assets/5014b513-1686-4e31-9b10-3d49b3d3e9b1" />
</p>

The didactic process for teaching control engineering is often overly focused on theory and lacks practical implementation and hands on experience. In numerous universities the didactic tools and lab equipment for control engineering and mechatronics is simply not available, since a single laboratory tool for feedback control costs in the order of tens of thousands of dollars. Even if the tools are available in the laboratory, students cannot take these home and complete assignments or experiment outside of the academic environment.

Our aim is to design feedback control experimental devices that can fit on an Arduino shield and provide an application programmer's interface (API) and examples for students, educators and researchers.

# About the Shields

Currently the reference designs of these shields are available:
* [AeroShield](https://github.com/automationshield/AutomationShield/wiki/AeroShield) - motor speed and angle feedback experiment
* [MagnetoShield](https://github.com/automationshield/AutomationShield/wiki/MagnetoShield)  - a magnetic levitation feedback  experiment
* [FloatShield](https://github.com/automationshield/AutomationShield/wiki/FloatShield) - a floating ball feedback experiment
* [FurutaShield](https://github.com/automationshield/AutomationShield/wiki/FurutaShield) - a rotary inverted pendulum feedback eperiment
* [BOPShield](https://github.com/automationshield/AutomationShield/wiki/FurutaShield) - a ball-on-plate feedback eperiment
* [HeatShield](https://github.com/automationshield/AutomationShield/wiki/HeatShield)  - a thermal system feedback experiment
* [MotoShield](https://github.com/automationshield/AutomationShield/wiki/MotoShield-R2) - motor speed and position feedback experiment
* [OptoShield](https://github.com/automationshield/AutomationShield/wiki/OptoShield) - a low cost optical feedback experiment
* [LinkShield](https://github.com/automationshield/AutomationShield/wiki/LinkShield) - a rotational link feedback experiment
* [BoBShield](https://github.com/automationshield/AutomationShield/wiki/BoBShield) - the classical ball-on-beam (seesaw) control experiment
* [PressureShield](https://github.com/automationshield/AutomationShield/wiki/BlowShield) - a pressure control experiment
* [BicopShield](https://github.com/automationshield/AutomationShield/wiki/BicopShield) - a bicopter control experiment

## Where can I buy an AutomationShield Device?

Unfortunately we lack the infrastructure to manufacture, market and sell the shields en-masse, to individuals, using a online shop and at low price points. We may be able to help to equip a laboratory with custom and hand-made devices, please contact us at [automationshield.stuba@gmail.com](mailto:automationshield.stuba@gmail.com) for more information and a quote. 

However, remember this is an open-source hardware project and you are welcome to manufacture your own devices. We only ask you not to sell these commercially and to give credit in references to our work. Here, we include downloadable CAD files for the PCB, a list of required components and in some cases files necessary for 3D printing. A major design goal while making the boards was low-cost, simplicity and universality. We always attempt to exclude exotic mechanical or electrical components. The files necessary to produce the circuit boards are available for download, these can be sent to PCB manufacturing services and made for as low as $5 for 10 pieces. Making the shield itself is a great educational experience too!

You can also find the latest files for PCBs and 3D-printed parts in this [repository](https://github.com/automationshield/AutomationShield-Hardware). There may be newer releases of some shields than those presented in this Wiki.

# About the Library [![Build Status](https://travis-ci.org/gergelytakacs/AutomationShield.svg?branch=master)](https://travis-ci.org/gergelytakacs/AutomationShield) [![CodeFactor](https://www.codefactor.io/repository/github/gergelytakacs/automationshield/badge)](https://www.codefactor.io/repository/github/gergelytakacs/automationshield) [![Codacy Badge](https://api.codacy.com/project/badge/Grade/bae54207cca24ef2929c38b87e279764)](https://app.codacy.com/app/gergelytakacs/AutomationShield?utm_source=github.com&utm_medium=referral&utm_content=gergelytakacs/AutomationShield&utm_campaign=Badge_Grade_Dashboard) [![DOI](https://zenodo.org/badge/126338636.svg)](https://zenodo.org/badge/latestdoi/126338636)


The main role of the software part of the AutomationShield project is to provide C/C++ source code to manage inputs and outputs to the individual boards. In other words, the library is an application programming interface (API), so that students and educators can focus on feedback control design, instead of programming low-level hardware drivers. In addition to this, the AutomationShield library aims to provide complete routines for implementing precise timing for control. The library contains numerous examples that implement examples in system identification an feedback control. The library contains examples written for the Arduino IDE, MATLAB and Simulink. Those who do not wish to complete the hardware may still benefit from the library, as there are numerous experimental measurements that can be used for system identification tasks and feedback control simulations based on the physical hardware.

## Supported Shields and Software

The library currently supports the following AutomationShield hardware in their respective release (R) versions:
|                | Release | Beta | Hardware  | 
|----------------|---------|-------|----------|
| AeroShield     | ✅      |       | R3      |
| MagnetoShield  | ✅      |       | R4      | 
| FloatShield    | ✅      |       | R4      | 
| FurutaShield   | ✅      |       | R1      | 
| BOPShield      | ✅      |       | R1      |         
| BOBShield²      | ✅      |       | R2      |  
| MotoShield²     | ✅      |       | R1      |
| PressureShield² | ✅      |       | R2      | 
| HeatShield²     | ✅      |       | R1      | 
| OptoShield²     | ✅      |       | R1      | 
| BicopShield²    | ✅      |       | R1      |
| LinkShield²     | ✅      |       | R1      | 

- ¹ Under development
- ² Requires revision
- ³ Hardware has not been realized yet.

The current status of the library for individual API is as follows:

|                | Arduino | MATLAB | Simulink⁵ |STM32| Python | LabView | Octave | Scilab |
|----------------|---------|--------|-----------|-----|---------|---------|--------|--------|
| AeroShield     | ✅      | ✅    | ✅        | 🟡   | ✅⁵     |         |        |        |
| MagnetoShield  | ✅      | ❌¹   | ✅        | 🟡   | ✅³⋅⁵      | ❌¹⋅²   | ❌¹    | ❌¹    |
| FloatShield    | ✅      | ✅¹⋅⁴ | ✅        |  🟡   |  c⁵       |         |        |        |
| FurutaShield   | ✅      |       | ✅        | ✅ |         |         |        |        |
| BOPShield      | ✅      |       | ✅        |  |         |         |        |        |
| BOBShield      | ✅      |       | ✅        |     |         |         |        |        |
| MotoShield     | ✅      | ✅¹   | ✅        |     |         |         |        |        |
| PressureShield | ✅      | ✅    | ✅        |    |        |         |        |        |
| HeatShield     | ✅      | ✅¹   | ✅        |    |       |         |        |        |
| OptoShield     | ✅      | ❌¹   | ✅        |    |      |         |        |        |
| BicopShield    | ✅      |       | ✅         |   |     |         |        |        |
| LinkShield     | ✅      | ❌¹   |            |   |    |         |        |        |

- 🟡 In progress
- ❌ Can not be deployed for technical reasons.
- ¹ Serial communication only, no deployment possible.
- ² LabView LINX: lower end of loop speed is about 140 Hz (7 ms) for a LED toggle example. Tested with LabView 2020.
- ³ CircuitPython
- ⁴ Works for FloatShield R1-R3. Currently under development for R4 - it is likely to be implementable.
- ⁵ Python interface for communication with AutomationShield
- ⁶ An Arduino Mega2560 is recommended for the Simulink API. External mode and data logging is not guaranteed to work on the Arduino Uno for its limited memory.

<!-- ¹ ² ³ ⁴ ⁵ ⁶ ⁷ ⁸ ⁹ -->

The library implements the following feedback control concepts in real-time hardware examples in at least one of the API for at least one supported prototyping board:

|                | Model¹  | Identification² | PID³ |  LQ⁴  | MPC⁵  | PP⁶  |Kalman⁷ | Luenberger⁸ |
|----------------|---------|-----------------|------|-------|-------|------|--------|-------------|
| AeroShield     |✅        |✅             |✅    |✅     |      |       |        |             |
| MagnetoShield  |✅       |✅              |✅    |✅    |✅    |✅    | ✅     | ✅         |
| FloatShield    |✅       |✅              |✅    |✅    |✅    |      | ✅     |             |
| FurutaShield   |✅       |✅              |✅    |✅    |✅    |      | ✅⁹     |             |
| BOPShield      |✅       |                 |✅    |✅    |       |      |        |             |
| BOBShield      |✅       |✅              |✅    |✅    |       |      |        |             |
| LinkShield     |✅       |✅              |✅ᵝ   | ✅    |      |✅     | ✅        |             |
| MotoShield     |✅       |✅              |✅    |       |      |       |        |             | 
| PressureShield |          |✅              |✅    |✅    |      |       |        |             |
| HeatShield     |✅       |✅              |✅    |       |      |       |        |             |
| OptoShield     |          |✅             |✅    |       |      |       |        |             |
| BicopShield     |✅        |✅             |✅    |✅     | ✅     |       | ✅       |             |
| FurutaShield    |✅        |✅            |       |✅     |✅   |       |✅        |             |             
| TugShield      |       
| TempShield     |          |                |       |       |      |       |        |             |    


- ¹ Mathemaical-physical analysis of the system dynamics
- ² Experimental system identification
- ³ Proportional-Integral-Derivative (PID) control
- ⁴ Linear Quadratic (LQ) control
- ⁵ Model Predictive Control 
- ⁶ Pole placement
- ⁷ Kalman filtering
- ⁸ Luenenberger observer
- ⁹ Extended kalman filter 
- ᵝ According to the Positive Position/Velocity Feedback variant
- ᵞ Contains bugs

## How to Get the Library

If you are not familiar with Git, please download the latest release of the library from the [Releases](https://github.com/automationshield/automationshield/releases) section, as the production code download does not include certain dependencies. Search for the `AutomationShield_vX.Y.tar` file in the Assets, where `vX.Y` is the major and minor version number of the release. Do not use the Source Code files in the Assets, since these lack the dependent code as well.

For those who wish to use Git, this repository contains submodules. Therefore, use:

```bash
git clone --recurse-submodules https://github.com/automationshield/automationshield
```

to clone the repository together with its submodules.

If you have already cloned the repository, the submodule directories in `src/lib/` may be empty. In that case, initialize them by running:

```bash
git submodule update --init --recursive
```

### Arduino IDE Quick Start
- In case you have cloned the repository in Git, please create a Zip archive, then open the Arduino IDE and read the archive `Tools > Include Library > Add .ZIP Library`.
- You may browse for examples in `File > Examples > AutomationShield`

### Simulink Quick Start
- Download and install MATLAB / Simulink R2019a or newer. Be sure to install Simulink Coder and [Embedded Coder](https://www.mathworks.com/products/embedded-coder.html) and [DSP System Toolbox](https://www.mathworks.com/products/dsp-system.html) features along with the base installation. In case your current installation does not support these features, go to  `Add-Ons > Get Add Ons` and find the missing packages.
- Install [Simulink Support Package for Arduino Hardware](https://www.mathworks.com/matlabcentral/fileexchange/40312-simulink-support-package-for-arduino-hardware). On the `Home` tab find `Add-Ons > Get Hardware Support Packages` then find the Simulink Support Package for Arduino Hardware. Click `Install` and follow the usual installation procedure. Installing a support package requires a MathWorks account.

Tips:
- We recommend you to use the Arduino Mega2560 for the AutomationShield Simulink API. Simulink examples should run on the Arduino Uno for most cases, but data logging and interactive (External) mode is not guaranteed to work on the Uno. The Simulink compilation process decides whether this functionality will fit into the available memory of the board, and according to our experience, this may change from Simulink release to release - even for the same example.
- Should you run into the `rtiostream.h` missing error, follow [this](https://www.mathworks.com/matlabcentral/answers/343237-fatal-error-rtiostream_utils-h-no-such-file-or-directory) procedure.