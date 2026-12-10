# Nathan's Project Showcase

Hi there! My name is Nathan Uhunsere, I hold an M.S. in Computer Engineering from the University of Massachusetts Lowell, and this repository showcases some of my work.

I have a big interest in the interface between software and hardware. That means a lot of embedded systems and robotics. That's enough spiel, though. The show part of show and tell is usually the more engaging part.


# Embedded Systems & Hardware
## [_DE10-Lite FPGA Fractal Generator_](https://www.youtube.com/watch?v=ypL_eSWwnSk)
<img width="357" height="267" alt="image" src="https://github.com/user-attachments/assets/cc960d42-b9c8-42fe-b3ce-6cbbb49dcb72" />

•	Designed a VHDL video engine rendering Mandelbrot and Julia sets sets in real time at 800×600 @ 60 Hz on a 40 MHz pixel clock.

• Implemented pipelined RTL architecture for real-time fractal computation. 

• Built modular RTL blocks with defined interfaces, generating the 40 MHz pixel clock with a PLL and implementing VESA-compliant 800×600 sync timing.

## [_Cube "Cooker"_](https://studentuml-my.sharepoint.com/:v:/g/personal/nathan_uhunsere_student_uml_edu/IQAF4RLn-ykkTpmNC16gzGhKARBo0tY8LtZdKumuNyOQCuw?e=xo9Fcj)
<img width="360" height="404" alt="image" src="https://github.com/user-attachments/assets/8dd430aa-f5b4-4c71-9151-0177f97468ea" />
<img width="342" height="467" alt="image" src="https://github.com/user-attachments/assets/15ee02e4-efd3-4f63-a121-2cb3a2b02e43" />

•	Developed embedded firmware in C for a Raspberry Pi Pico 2W to control a cube intake and dispensing mechanism deployed across a 21-participant physical-vs-virtual (Overcooked-inspired) Human-Robot Interaction study.

•	Integrated a beam-break sensor for cube detection and a stepper motor driving a custom 3D-printed rack-and-pinion mechanism for controlled dispensing.

•	Designed and fabricated a laser-cut enclosure to house the electronics and mechanical components.

# Reaction Wheel Attitude Control Test Bed (In Prohress)
• Built a hardware-in-the-loop test bed in which C firmware on a Raspberry Pi Pico 2W closes a PID attitude loop against a Python spacecraft simulation over USB serial.

• Modeled a reaction wheel coupled to a spacecraft body to simulate single-axis attitude dynamics.

# Robotics & Autonomy
## [_Collaborative Experiment with Boston Dynamics Spot_](https://youtu.be/6kLxo6vfwpY)

<img width="895" height="406" alt="image" src="https://github.com/user-attachments/assets/91cdef4e-39ba-4b7e-8442-ffc2b8bd44d2" />

•	Designed and executed a human-robot materials transport task inspired by Overcooked.

•	Built environment and task logic for navigation within a mock kitchen.

## [_Symbolic + DMP Motion Planner for Spot_](https://youtu.be/kHK0MJj7-6w)

<img width="674" height="359" alt="image" src="https://github.com/user-attachments/assets/5b1fa5fd-2353-45bb-89b2-2c0dca45534e" />

•	Integrated PyperPlan with Dynamic Movement Primitives (DMPs) for pick-translate-place block-stacking on physical Spot hardware.

•	Executed end-to-end symbolic-to-physical task planning using hardcoded block locations.

•	Bridged the planning and trajectory pipeline with the Boston Dynamics Spot SDK.


## Duckiebot Autonomous Lane Controller

<img width="975" height="419" alt="image" src="https://github.com/user-attachments/assets/bfa022cc-6bc8-4ecd-8ff6-5587bbc81171" />

•	Developed a ROS2 lane-following controller for a Duckiebot platform using OpenCV for real-time lane detection and a PID controller for closed-loop steering correction. 

•	Processed onboard camera feed to extract lane boundaries and compute heading error as a control input, achieving reliable lane tracking at consistent speed.

## Robosuite Panda 6-DOF Arm Pick-and-Place Simulation

<img width="709" height="461" alt="image" src="https://github.com/user-attachments/assets/722639de-72dd-4d7f-9b4d-f3374485f193" />

•	Implemented a pick-and-place task using Dynamic Movement Primitives in MuJoCo/Robosuite.

•	Developed grasping logic and randomized environment tests.

# Electronics & Circuits
## [_DIY Analog Stylophone_](https://www.youtube.com/watch?v=hMT3RbpJPrc)
<img width="463" height="254" alt="image" src="https://github.com/user-attachments/assets/03fac225-4088-4247-86a4-6c442041f5fb" />

•	Designed and built an analog stylophone.

•	Used 555 timers for fully tunable audio oscillation.

•	Constructed and validated analog signal path.

# Design & Fabrication
## _3D Printed Test Development Asset_

•	Designed a modular 3D-printed test fixture in Autodesk Fusion for a semiconductor equipment test team.

•	Reduced test labor time by ~75%.

•	Used for repeated validation cycles.



