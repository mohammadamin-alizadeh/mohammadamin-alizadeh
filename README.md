# Mohammadamin Alizadeh 🛰️

MSc student in Computer Engineering (Computer Systems Architecture) at the
Faculty of Computer Science and Engineering, Shahid Beheshti University, Tehran.

I work on **co-simulation** and **digital twins** for satellite subsystems,
in particular the attitude determination and control subsystem (ADCS).
My thesis is a **hybrid digital twin** for a satellite ADCS: a physics-based
MATLAB/Simulink model, coupled to a mission analysis environment and
complemented by a data-driven layer.

## Featured project

### [stk-ros2-bridge](https://github.com/SBU-CPS-Lab/stk-ros2-bridge)

A ROS 2 bridge for Ansys/AGI STK 12.6 with lockstep and free-run
co-simulation, a MATLAB client and ADCS digital twin, and the ACAV case
study (does an imaging schedule that is feasible on geometry alone
survive the attitude dynamics?). Developed at
[SBU-CPS-Lab](https://github.com/SBU-CPS-Lab); I am its main contributor.

- The bridge owns scenario time and advances STK, a Simulink twin and a
  scheduler through a per-step barrier, so repeated runs are reproducible.
- STK computes orbit (HPOP) and sensor access from the attitude the
  controller actually achieves.
- Startup checks catch frame, unit and quaternion conventions that STK
  accepts silently.

## Tools

Python · MATLAB/Simulink · ROS 2 · Ansys STK · LaTeX · Git

## Links

- Website: [mohammadamin-alizadeh.github.io](https://mohammadamin-alizadeh.github.io)
