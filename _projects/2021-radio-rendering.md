---
layout: project
title: System Dynamics
description: Final Report Summary — Dissection and Dynamic Modeling of a Sphero SPRK+ Spherical Robot (MAE 3260)
image: /assets/images/SLF.jpg
---
 
<div style="border:1px solid #ddd; border-radius:10px; padding:1rem 1.25rem; margin:1rem 0 1.5rem 0; background:#fafafa;">
  <h2 style="margin-top:0;">Report Navigation</h2>
  <p style="margin-bottom:0.5rem;">Use the links below to jump to each part of the final report summary.</p>
  <ul style="margin-bottom:0;">
    <li><a href="#overview">Overview</a></li>
    <li><a href="#dissection">Dissection and Assumptions</a></li>
    <li><a href="#modeling">Governing Equations and State-Space Model</a></li>
    <li><a href="#open-loop">Open-Loop Analysis</a></li>
    <li><a href="#controller">Feedback Controller Design</a></li>
    <li><a href="#conclusion">Conclusion</a></li>
    <li><a href="#references">References</a></li>
  </ul>
</div>
 
This page summarizes our final report on the dissection and dynamic modeling of a Sphero spherical robot.
 
---
 
## <a id="overview"></a>Overview
 
We dissected a Sphero SPRK+, a spherical robot with an internal two-wheeled carriage that rolls an outer shell. After opening the shell and taking measurements, we modeled the motor, built a linearized state-space model of the rolling dynamics, analyzed the open-loop step and frequency response, and designed a feedback controller for command following and disturbance rejection.
 
| Team Member | Role | Portfolio |
|---|---|---|
| Kyler Lin | Dissect the Sphero, understand the drivetrain, take measurements | [Portfolio](https://cornell-mae-ug.github.io/fa25-portfolio-kyler-lin/) |
| Jacquelyn Monahan | Derive governing equations, transfer functions, and linearized state-space model | [Portfolio](https://cornell-mae-ug.github.io/fa25-portfolio-jackie-mon20/projects/2021-radio-rendering/) |
| Swati Sriram | Build the model in MATLAB/Simulink; analyze open-loop step and frequency response | [Portfolio](https://cornell-mae-ug.github.io/fa25-portfolio-ss4325-hub/projects/2022-trig-analysis/) |
| Felicity Wu | Design a feedback controller; test command following and disturbance rejection | [Portfolio](https://cornell-mae-ug.github.io/fa25-portfolio-fyw5/projects/2026-systems/) |
 
**MAE 3260 concepts used:** state-space modeling, linearization, transfer functions, Bode plot analysis, PID control.
 
---
 
## <a id="dissection"></a>Dissection and Assumptions
 
*Kyler Lin*
 
The Sphero is driven by a pendulum: no internal component touches the ground. Two wheels on the carriage press against the inside of the shell, and the carriage hangs below the shell center. When the wheels turn, the shell rolls and the carriage swings forward by a lean angle ϕ. Gravity acting on the offset mass provides a restoring torque that lets the Sphero accelerate, brake, and hold speed. A stripped screw kept us from seeing the components under the PCB.
 
| Component | Qty | Findings |
|---|---|---|
| Shell | 1 | Hollow, 42 g, outer radius 36.5 mm; modeled as a thin spherical shell |
| Carriage + pendulum mass | 1 | 139 g (181 g total − 42 g shell); sets the lean dynamics |
| DC motors with encoders | 2 | FP130-KT/14225/DV; encoders measure wheel speed |
| Drive wheels + gears | 2 | Gear reduction between each motor and wheel |
| Circuit board | 1 | Microcontroller, IMU, and motor driver chips |
 
Because the carriage is a lightly damped pendulum, starting or stopping makes it swing back and forth. The IMU measures carriage tilt and the encoders measure wheel speed, so the board can adjust motor torque to damp the swing.
 
**Simplifying assumptions**
- Straight-line, planar motion only (no steering)
- Rolling without slipping on a flat surface, x = Rθ
- Shell is a thin spherical shell, I_s = (2/3)MR²
- Carriage is a single rigid pendulum with its center of mass a distance l below the shell center; small lean angle (sin ϕ ≈ ϕ)
- Two identical motors combined into one torque source, with a constant supply voltage
- Linear rolling resistance, modeled as bω
 
---
 
## <a id="modeling"></a>Governing Equations and State-Space Model
 
*Jacquelyn Monahan*
 
Using the dissection measurements and assumptions above, we derived the governing equations for the shell and pendulum, then linearized them about the upright carriage position. This produced the transfer functions and the state-space model (based on [1]) used in the MATLAB analysis below. The parameters l, I_c, N, and b feed directly into the state-space matrices.
 
---
 
## <a id="open-loop"></a>Open-Loop Analysis
 
*Swati Sriram*
 
**Key parameters**
 
| Parameter | Value | Source |
|---|---|---|
| Gear reduction, N | 5.429 | Measured from gear teeth |
| Carriage COM offset, l | 0.01 m | Approximated mass distribution |
| Carriage inertia, I_c | 6.52 × 10⁻⁵ kg·m² | Approximated as rectangular carriage |
| Motor resistance, R_m | 5.825 Ω | Estimated from datasheet |
| Torque constant, K_t | 0.00737 N·m/A | Estimated from datasheet |
| Back EMF, K_e | 0.00737 V·s/rad | Estimated from datasheet |
| Motor inductance, L_m | 0.1 mH | Assumed |
 
Since our Sphero was nonfunctional and no exact motor datasheet was available, motor constants came from a comparable brushed DC motor [2]. We neglected mechanical damping and included only back-EMF.
 
**Step response (0.1 V to both motors)**
- The carriage oscillates between about ±4° before settling to 0°, and constant voltage gives constant velocity.
- Velocity settles at 0.0279 m/s with 59.34% overshoot and a 3.94 s settling time.
 
**Poles**
- All poles besides the origin are in the left half-plane.
- The dominant complex pair (−0.929 ± 7.37j) has a natural frequency of 7.43 rad/s and a damping ratio of 0.125, confirming the carriage acts as a lightly damped pendulum.
- Dominant mechanical time constant is 1.08 s; the electrical time constant is about 17.2 μs.
 
**Frequency response**
- The Bode plots show carriage resonance near 7.4 rad/s and an antiresonance at 22 rad/s.
 
---
 
## <a id="controller"></a>Feedback Controller Design
 
*Felicity Wu*
 
In both programming and joystick modes, the Sphero is open-loop for position: the user provides the feedback by watching and steering. Velocity, however, can be treated as closed-loop because the encoders and IMU measure wheel speed and carriage tilt.
 
**Design goals (step in commanded speed):** overshoot < 5% and 2% settling time < 3 s.
 
**Why PID**
- **P** pushes harder the further speed is from target, but leaves steady-state error and cannot reject disturbances such as slopes.
- **I** removes steady-state error, even with disturbances, but alone would worsen the carriage wobble.
- **D** reacts to the rate of change and damps the wobble.
 
**Tuning:** gains were found by pole matching with ζ = 0.8 (keeps overshoot below 5%, which needs ζ ≥ 0.7), ω_n = 4 rad/s, and a third pole at s = −12 so it dies out quickly.
 
**Result:** the PID-controlled speed rises smoothly and settles in 1.4 s, and the carriage leans only about 2° before returning upright, instead of swinging between −4° and +3° in open loop.
 
---
 
## <a id="conclusion"></a>Conclusion
 
Dissecting the Sphero showed that it moves like a pendulum-driven rolling system. Our linearized model predicted a lightly damped carriage (ζ ≈ 0.125, ω_n ≈ 7.43 rad/s), and a PID controller designed by pole placement met the design goals, cutting settling time from 3.94 s to 1.4 s while greatly reducing the carriage wobble. Limitations include the nonfunctional unit, motor parameters estimated from a comparable datasheet, and the planar, small-angle assumptions.
 
---
 
## <a id="references"></a>References
 
**Dissection**
1. "Sphero SPRK+ Edition," Core Electronics. [Online]. Available: https://core-electronics.com.au/sphero-sprk-edition.html. [Accessed: Dec. 7, 2026].
2. G. C. Schroll, "Design of a spherical vehicle with flywheel momentum storage for high torque capabilities," B.S. thesis, Dept. Mech. Eng., MIT, Cambridge, MA, USA, 2008. [Online]. Available: https://dspace.mit.edu/bitstream/1721.1/45296/2/311867673-MIT.pdf. [Accessed: Dec. 7, 2026].
 
**Governing equations**
 
[1] G. C. Schroll, "Dynamic model of a spherical robot from first principles," M.S. thesis, Dept. Mech. Eng., Colorado State Univ., Fort Collins, CO, USA, 2010. [Online]. Available: https://core.ac.uk/download/354390219.pdf. [Accessed: Dec. 7, 2026].
 
**MATLAB modeling**
 
[2] Mabuchi Motor Co., Ltd., "FF-130SH-14230 Motor Specifications." [Online]. Available: https://product.mabuchi-motor.com/detail.html?id=25. [Accessed: Dec. 7, 2026].
 
[3] MathWorks, "Control System Toolbox Documentation," MATLAB Help Center. [Online]. Available: https://www.mathworks.com/help/control/. [Accessed: Dec. 7, 2026].
 
**Controller design**
1. "Sphero SPRK+ User Manual," Manuals+. [Online]. Available: https://manuals.plus/asin/B01GZ1S7OS. [Accessed: Dec. 7, 2026].
2. Sphero, "Movements," Sphero Edu JavaScript Wiki. [Online]. Available: https://sites.google.com/sphero.com/sphero-edu-javascript-wiki/movement. [Accessed: Dec. 7, 2026].
 
