# Autonomous LEGO Mindstorms NXT Line-Following Robot

An autonomous robot designed to follow a black line, detect and collect a cube, transport it, and release it at a designated drop zone without human intervention. Built using LEGO Mindstorms NXT and programmed using NXT Scratch and NXC.

Developed for **RCB4813/RBB4813 – Robotics and Automation, September 2026**.

<p align="center">
  <img src="NXTRobot_Front_45.jpeg" alt="Final LEGO NXT robot" width="700">
</p>

| Mission success | Fastest official run | Average completion time |
| :---: | :---: | :---: |
| **100% (3/3 runs)** | **47.6 s** | **49.8 ± 1.9 s** |

## Demonstration

[**Watch the official presentation-day demonstration (MP4)**](https://github.com/Nexus0270/LEGO-NXT-Autonomous-Line-Following-Robot-with-Gripper/issues/1#issue-6736611424)


## Robot Specifications

| Parameter | Specification |
| --- | --- |
| Controller | LEGO Mindstorms NXT Intelligent Brick |
| Dimensions (L × W × H) | 32 × 17 × 11 cm |
| Mass (with battery) | 800 g |
| Drive system | Two-wheel differential drive with rear caster |
| Drive motors | 2 × NXT Interactive Servo Motor |
| Gripper motor | 1 × EV3 Medium Motor |
| Line detection | 2 × NXT Light Sensor |
| Object detection | 1 × NXT Ultrasonic Sensor |
| Light sensor clearance | 8 mm |
| Maximum gripper opening | 156 mm |
| Tested payload | 4 × 4 × 4 cm cube (24 g) |
| Programming | NXT Scratch and NXC |
| Mission time limit | 180 s |

### Robot Design

The robot uses a modified 3-motor chassis with additional structural supports and a gear-driven claw adapted from GrabBot. Two front-mounted light sensors provide line tracking, while a downward-facing ultrasonic sensor detects the cube. Rubber pads on the claw improve grip during transport.

| Side view | Rear view |
| :---: | :---: |
| <img src="NXTRobot_Side.jpeg" alt="Robot side view" width="400"> | <img src="NXTRobot_Back_45.jpeg" alt="Robot rear view" width="400"> |
| **Top view** | **Underside** |
| <img src="NXTRobot_Top.jpeg" alt="Robot top view" width="300"> | <img src="NXTRobot_Bottom.jpeg" alt="Robot underside" width="300"> |

[Robot mass measurement](NXTRobot_Weight.jpeg)

## How It Works

### Line Following and PID Control

Both light sensors are calibrated against the black tape, floor and white drop-zone paper before each run. The left sensor tracks the edge of the black line, while the right sensor detects sharp right turns.

The left sensor reading is normalised to a scale of 0–100, where 0 represents black and 100 represents the floor. The target is 50, corresponding to the line edge.

The steering correction is calculated using a PID-based controller:

$$
\text{Error} = 50 - \text{Normalised sensor reading}
$$

$$
\text{Steering} = K_p e + K_i \sum e + K_d(e-e_{\text{previous}})
$$

The steering correction is added to one motor command and subtracted from the other, allowing the robot to steer back towards the line. The robot also reduces its base motor command when the error increases, helping it negotiate curves.

| Final controller setting | Value |
| --- | ---: |
| Proportional gain (Kp) | 0.60 |
| Integral gain (Ki) | 0 |
| Derivative gain (Kd) | 6.00 |
| Base motor command before pickup | 100% |
| Base motor command during transport | 90% |

The final controller operates as **PD control** because the integral gain was set to zero to reduce overshoot. A separate sharp-right-turn routine overrides normal steering when required.

### Object Detection and Gripping

- The ultrasonic sensor detects the cube when two consecutive readings are 7 cm or less.
- The robot moves forward slightly to centre the cube and closes the motorised claw.
- It resumes line following until either light sensor detects the white drop-zone paper on two consecutive readings.
- The robot then releases the cube, reverses and stops. A transport timeout also triggers the release sequence.

### State Machine

The program follows a state-based sequence, from sensor calibration to mission completion. Each state performs a specific operation and transitions when its corresponding condition is met. The diagram also shows the sharp-turn overrides, line recovery and transport timeout.

<p align="center">
  <img src="state_machine.png" alt="State machine showing calibration, opening, following, creeping, gripping, line recovery, transport, release and completion" width="900">
</p>

## Testing and Results

Three official runs were conducted with sensor calibration before each run. All three completed line following, pickup, transport and release without human intervention.

| Run | Completion time | Mission result |
| --- | ---: | :---: |
| 1 | 47.6 s | Pass |
| 2 | 50.5 s | Pass |
| 3 | 51.2 s | Pass |
| **Mean ± SD** | **49.8 ± 1.9 s** | **3/3 successful** |

All runs finished within the 180-second mission limit. The average reported line-tracking error was 31% on the normalised sensor scale, with occasional line skipping on tight curves. The robot recovered without intervention in all three runs.

Main limitations include high-speed tracking on tight curves, short AA battery life and the absence of a sensor to confirm that the cube has been grasped. The observed success rate is based on three official trials.

## Running the Robot

### 1. Connect the Hardware

| Port | Component |
| --- | --- |
| A | EV3 Medium Motor (gripper) |
| B | Right drive motor |
| C | Left drive motor |
| S1 | Right light sensor |
| S3 | Left light sensor |
| S4 | Ultrasonic sensor |

### 2. Load the Program

- **Scratch:** Open [LineGrip.json](LineGrip.json) in a compatible NXT Scratch environment.
- **NXC:** Compile [LineGripPID.nxc](LineGripPID.nxc) using an NXC-compatible toolchain.

Connect the NXT brick to the computer and transfer the program using the selected programming environment.

### 3. Calibrate and Start

1. Power on the NXT brick and run the program.
2. Follow the calibration prompts for the black tape, floor and white paper for both light sensors. Press the orange centre button to confirm each reading.
3. Calibrate the ultrasonic sensor over an empty section of the floor.
4. Place the robot at the starting position with its left light sensor on the right edge of the black line.
5. Press the orange button to start the autonomous mission.
6. Once the mission is complete, the NXT screen displays the transport time, total completion time and average sensor error.

## Project Files

| File | Description |
| --- | --- |
| [LineGrip.json](LineGrip.json) | NXT Scratch program |
| [LineGripPID.nxc](LineGripPID.nxc) | NXC source code |
| [NXT_Report.pdf](NXT_Report.pdf) | Full technical report, methodology and results |
| [NXTRobot_RunVideo.mp4](NXTRobot_RunVideo.mp4) | Official presentation-day demonstration |
| [state_machine.png](state_machine.png) | Program state machine |

## Contributors

- Muhammad Hakeem bin Muhamad Ramizal
- Syarifuddin Bin Alan Taslim

Group 11 – Robotics and Automation, September 2026.

## Design References

- [NXT 3-Motor Chassis](https://nxtprograms.com/NXT2/3-motor_chassis/index.html) – chassis reference.
- *LEGO MINDSTORMS NXT One-Kit Wonders* (No Starch Press, 2008) – GrabBot gripper reference.
