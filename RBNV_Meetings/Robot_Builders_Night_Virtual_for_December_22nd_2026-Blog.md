# Seeing Around Corners and Learning to Balance: Robot Builders Night Virtual, December 22, 2026

How can a robot find a lost dog concealed behind a fence? Can a vehicle recognize a police car hidden by a billboard? And what is the best way to learn the control theory behind a self-balancing robot without repeatedly crashing real hardware?

These questions connected perception, autonomous driving, and simulation during the Dallas Personal Robotics Group’s December 22 Robot Builders Night Virtual meeting. Although the conversation was lighthearted, it highlighted an important robotics principle: different sensing problems require different combinations of hardware, software, and external information.

## The Challenge of Detecting Hidden Objects

Ed Mart proposed a practical application for enhanced machine perception: locating a lost dog behind a fence. Search and rescue is a compelling use case because the target may be only partially visible—or completely outside a sensor’s direct line of sight.

Conventional cameras generally cannot detect an object through an opaque barrier. However, a robotic search system could improve its chances by combining several approaches:

- **Multi-view perception:** A mobile robot or drone can change position to look through gaps or around an obstacle.
- **Thermal imaging:** A thermal camera may detect an animal’s heat signature when the barrier does not fully block infrared radiation.
- **Acoustic sensing:** Microphone arrays can estimate the direction of barking, movement, or other sounds.
- **Radar:** Some radar systems can detect motion or estimate range through selected nonmetallic materials, although performance depends heavily on the barrier.
- **Radio-based localization:** A pet’s Bluetooth, GPS, or other radio-enabled collar can provide information unavailable to optical sensors.
- **Sensor fusion:** Combining uncertain observations from multiple sensors can produce a more useful estimate than relying on any single modality.

This is distinct from true **non-line-of-sight imaging**, in which reflected light, radio waves, or sound are analyzed to infer objects that are not directly visible. Such methods are an active research area, but they remain dependent on environmental geometry, sensor quality, and significant computation.

For a practical lost-pet robot, mobility may be more valuable than exotic sensing. Moving to a new viewpoint, building a map, and tracking weak visual or acoustic clues can often turn an impossible observation into a solvable search problem.

## Vehicle Perception Versus Crowdsourced Knowledge

The discussion then shifted to whether Tesla’s perception system could identify a police vehicle hidden behind a billboard. Carl Ott was skeptical and joked that [Waze](https://www.waze.com/) would be a better tool for locating a reported speed trap.

The comparison illustrates the difference between two complementary forms of perception.

### Onboard sensing

A vehicle’s cameras and other available sensors interpret the immediate driving environment. Depending on the system, this may include:

- Lane boundaries
- Traffic signals and signs
- Nearby vehicles
- Pedestrians and cyclists
- Road edges and obstacles

If a billboard completely blocks a police vehicle from view, an optical perception system has no direct evidence from which to classify it. The vehicle might still observe indirect clues—such as brake lights ahead or unusual traffic behavior—but those clues do not reliably establish that a police car is present.

### Networked and crowdsourced information

Waze approaches the problem differently. It can warn a driver about a reported hazard or police presence even when that location is beyond the vehicle’s current sensor range. The information does not come from seeing through the billboard; it comes from other road users and networked data.

Crowdsourced reports have their own limitations. They can be outdated, inaccurate, duplicated, or absent. Onboard sensing is immediate but constrained by range and occlusion, while crowdsourcing extends awareness beyond line of sight but may lack certainty.

Future robotic and automotive systems will increasingly combine these layers:

1. **Local sensing** for immediate obstacle avoidance  
2. **Maps and prior knowledge** for route-level context  
3. **Vehicle-to-everything communication** for shared warnings  
4. **Crowdsourced reports** for events not represented in static maps  

The result is not literal vision through obstacles, but something closer to collective situational awareness.

## Driver Controls in an Era of Software-Defined Vehicles

Carl also recalled that Tesla drivers had been able to specify a speed offset relative to the posted speed limit for automated-driving features. He observed that the direct control appeared to have changed or disappeared following a software update.

Exact behavior can vary by vehicle, software version, driving mode, and region, so owners should consult the current in-car settings and official documentation. More broadly, the observation raises an important engineering issue: modern vehicles are software-defined products whose interfaces and behavior can change after purchase.

Over-the-air updates can add features and fix defects, but they can also:

- Move or rename controls
- Alter automation behavior
- Change default settings
- Remove options
- Require drivers to relearn familiar workflows

For safety-critical systems, interface stability and transparent release notes matter. A technically improved feature may still frustrate users if a familiar control disappears without a clear replacement or explanation.

## Learning Balance Control with MuJoCo

Harold Pulcher brought the evening back to hands-on robotics by sharing his [Mujoco-BalanceBot-Academy](https://github.com/pulcher/Mujoco-BalanceBot-Academy) repository. The project is intended as a learning environment for experimenting with balancing robots in [MuJoCo](https://mujoco.org/), an open-source physics engine widely used in robotics, biomechanics, optimization, and reinforcement-learning research.

A two-wheeled balancing robot is essentially an inverted pendulum. Its body naturally falls away from the upright position, so the controller must continuously drive the wheels to keep the center of mass above the contact point.

This compact platform introduces several core robotics concepts:

- **Dynamic modeling**
- **Feedback control**
- **State estimation**
- **Sensor noise and filtering**
- **Actuator limits**
- **Controller tuning**
- **Stability and disturbance rejection**

Common control approaches include PID control, state-space feedback, and linear-quadratic regulators. More advanced experiments may explore nonlinear control or reinforcement learning.

Simulation makes these techniques easier and safer to study. Parameters can be adjusted rapidly, experiments can be repeated under identical conditions, and failures do not damage motors, batteries, or frames. MuJoCo also provides visualization and access to simulated state information that would be difficult to measure perfectly on a physical robot.

The next challenge is the **sim-to-real gap**. A controller that performs well in simulation may struggle on real hardware because of wheel slip, backlash, latency, imperfect mass estimates, motor saturation, and noisy inertial sensors. Introducing these imperfections into simulation can make the learning process more realistic and the resulting controllers more robust.

Jim F.’s encouragement to Harold was brief, but it reflected an important strength of the DPRG community: sharing an educational project can help other builders move from theory to experimentation.

## A Common Theme: Useful Robots Manage Uncertainty

The meeting’s topics—from hidden dogs and occluded police cars to balancing robots—were connected by uncertainty.

A search robot must reason from incomplete observations. A driver-assistance system must distinguish what its sensors actually perceive from information supplied by maps or networks. A balancing controller must react to noisy measurements before a small error becomes a fall.

Robotics rarely provides perfect information. Successful systems instead combine sensing, modeling, external data, and feedback to make useful decisions despite incomplete knowledge. Projects such as BalanceBot Academy offer an accessible way to develop those skills before applying them to more complex physical machines.

## Suggested Visuals

- A diagram comparing **line-of-sight sensing**, **non-line-of-sight inference**, and **crowdsourced reporting**
- An illustration of a robot searching for a dog behind a fence using cameras, thermal imaging, and audio
- A free-body diagram of a two-wheeled inverted-pendulum robot
- A MuJoCo screenshot showing a simulated BalanceBot and its joint or sensor data
- A block diagram of the balance-control loop: **sensors → state estimate → controller → motors → robot**

## Resources

- [Mujoco-BalanceBot-Academy](https://github.com/pulcher/Mujoco-BalanceBot-Academy)
- [MuJoCo](https://mujoco.org/)
- [MuJoCo Documentation](https://mujoco.readthedocs.io/)
- [Waze](https://www.waze.com/)