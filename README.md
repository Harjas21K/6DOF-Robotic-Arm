# 6-DOF Robotic Arm | Mechanical Design & Mechatronics

## Project Overview

An original, modular, 3D-printed robotic arm designed in SolidWorks
and intended for Arduino-based motion control.

This project encompasses the complete engineering design process,
including mechanical design, CAD modeling, finite element analysis
(FEA), actuator sizing, electronics integration, firmware development,
manufacturing, assembly, and experimental validation.

**Author:** Harjas Khera  
**Mechanical Engineering | Michigan State University**  
**Status:** In Development

---

## Design Objectives

- Five rotational joints and one independently actuated gripper.
- Portable, freestanding base with removable stabilizer arms.
- Modular and serviceable mechanical architecture.
- Target reach of approximately 340 mm.
- Target payload of 100 g.
- Cost-effective manufacturing through FDM 3D printing.
- Arduino-based motion control.

Performance targets are subject to engineering analysis and testing.

---

## System Architecture

| Joint | Function | Proposed Actuator |
|---|---|---|
| J1 | Base Rotation | DS3225 |
| J2 | Shoulder Pitch | DS3225 |
| J3 | Elbow Pitch | DS3225 |
| J4 | Wrist Pitch | DS3225 |
| J5 | Wrist Rotation | MG90S |
| G1 | Gripper Actuation | MG90S |

**Microcontroller:** Arduino Uno

Actuator selection remains subject to torque calculations,
mechanical compatibility, and electrical requirements.

---

## Mechanical Design

### Current Design Progress

#### Base Assembly

<p align="center">
  <img src="base%20plate%201.png" width="48%">
  <img src="base%20plate%202.png" width="48%">
</p>

#### Stabilizer Arm

<p align="center">
  <img src="stabilizer%20arm.png" width="75%">
</p>

#### Stationary Housing and Integrated Servo Mount

<p align="center">
  <img src="servo%20mount%20part.png" width="75%">
</p>

All original mechanical components are modeled parametrically
in SolidWorks.

Key design features include:

- Circular baseplate.
- Six removable stabilizer arms.
- Weight-reduction cutouts.
- Anti-rotation locating rails.
- Integrated servo mounting system.
- Bearing-supported rotating base.
- Modular robotic joints.
- Replaceable mechanical components.
- Standardized fasteners.

### Component Register

| Part Number | Component | Status |
|---|---|---|
| RA-100 | Base Assembly | In Progress |
| RA-101 | Baseplate | Modeled |
| RA-102 | Stabilizer Arm | Modeled |
| RA-103 | Stationary Housing | In Progress |
| TBD | Rotating Waist | Planned |
| TBD | Shoulder Assembly | Planned |
| TBD | Elbow Assembly | Planned |
| TBD | Wrist Assembly | Planned |
| TBD | Gripper Assembly | Planned |

---

## Engineering Analysis

### Mechanical Calculations

- Static and dynamic joint loading.
- Actuator torque requirements.
- Center of gravity.
- Overturning stability.
- Bearing reaction forces.
- Fastener loading.
- Structural deflection.
- Power requirements.

### Finite Element Analysis (FEA)

Planned structural simulations include:

- Baseplate stress analysis.
- Stabilizer arm bending.
- Servo mount stress analysis.
- Shoulder and elbow loading.
- Stress concentration identification.
- Displacement analysis.
- Mesh convergence.
- Design optimization.

Simulation results will be documented following completion.

---

## Electronics and Control

The robotic arm will use an Arduino Uno to control six servo
actuators through PWM signals.

Planned electrical features:

- External regulated servo power supply.
- Power distribution system.
- Wiring and circuit diagrams.
- Joint calibration.
- Motion control.
- Mechanical travel limits.
- Gripper actuation.

---

## Arduino Firmware

The firmware will be developed using C/C++ in the Arduino IDE.

Planned functionality:

- Individual servo control.
- Joint angle calibration.
- Controlled movement transitions.
- Coordinated multi-joint motion.
- Gripper control.
- Serial communication.
- Forward and inverse kinematics.

---

## Manufacturing and Assembly

Components will primarily be manufactured using FDM 3D printing.

Manufacturing considerations include:

- Design for manufacturing and assembly (DFMA).
- Material selection.
- Printing orientation.
- Dimensional tolerances.
- Infill optimization.
- Fastener accessibility.
- Component serviceability.

Assembly drawings, STL files, print settings, and manufacturing
documentation will be included throughout development.

---

## Repository Structure

    CAD/
        Parts/
        Assemblies/
        Drawings/
        Reference_Components/
        STEP/

    Engineering/
        Calculations/
        FEA/

    Manufacturing/
        STL/
        Print_Settings/
        Fit_Coupons/

    Electronics/
        Wiring/
        Power/
        Schematics/

    Firmware/
        Servo_Bench_Test/
        Robotic_Arm_Control/

    Assembly/
        Photos/

    Testing/
        Results/

    Documentation/
        BOM.csv
        Design_Log.md
        Sources.md

    Media/
        Renders/
        Build_Photos/

---

## Development Roadmap

- [x] Concept development
- [x] Preliminary system architecture
- [x] Baseplate modeling
- [x] Stabilizer arm modeling
- [ ] Stationary housing completion
- [ ] Rotating waist design
- [ ] Shoulder and elbow mechanisms
- [ ] Wrist and gripper design
- [ ] Full CAD assembly
- [ ] Engineering calculations
- [ ] Finite element analysis
- [ ] Engineering drawings
- [ ] Component manufacturing
- [ ] Mechanical assembly
- [ ] Electronics integration
- [ ] Arduino firmware development
- [ ] System calibration
- [ ] Experimental validation
- [ ] Final design optimization
- [ ] Project demonstration

---

## Experimental Validation

The completed prototype will be evaluated based on:

| Parameter | Target |
|---|---|
| Payload Capacity | 100 g |
| Maximum Reach | 340 mm |
| Joint Range of Motion | TBD |
| Positional Repeatability | TBD |
| Structural Deflection | TBD |
| Power Consumption | TBD |
| Manufacturing Cost | TBD |

Measured results will be documented following prototype testing.

---

## Software and Tools

- SolidWorks
- SolidWorks Simulation
- Arduino IDE
- C/C++
- FDM 3D Printing

---

## Project Documentation

The repository will maintain a complete record of design
iterations, engineering decisions, calculations, manufacturing,
assembly procedures, and experimental results.

Third-party hardware models and reference resources will
be attributed in the project documentation.

---

## Author

**Harjas Khera**

Mechanical Engineering  
Michigan State University
