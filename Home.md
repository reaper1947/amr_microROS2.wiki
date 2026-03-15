### AMR microROS2 — User Guide

This document explains how to use the AMR microROS2 robot control firmware.

The system allows a ROS2 computer to communicate with a microcontroller using micro-ROS, enabling real-time robot motor control and odometry feedback.

This repository is designed for Autonomous Mobile Robot (AMR) platforms using differential drive kinematics.

# 1. System Architecture

The system connects ROS2 with the robot hardware through micro-ROS.

System pipeline:
```bash
ROS2 Computer
   │
   │ publishes
   ▼
cmd_vel
   │
   ▼
micro-ROS Agent
   │
   │ serial communication
   ▼
Microcontroller (ESP32 / Arduino / Teensy)
   │
   ▼
Motor Driver
   │
   ▼
Robot Motion
   │
   ▼
Encoder Feedback
   │
   ▼
Odometry Publisher
   │
   ▼
ROS2 /odom
```

# Explanation
| Component | Function |
|-----------|----------|
| ROS2 | High level robot control |
| cmd_vel | Velocity command |
| micro-ROS Agent | Bridge between ROS2 and microcontroller |
| Microcontroller | Executes motor control |
| Motor Driver | Drives motors |
| Encoder | Measures wheel movement |
| Odometry | Robot position estimation |

# 2. Repository Structure

Typical repository structure:

```bash
amr_microROS2
│
├── firmware
│   ├── main.cpp
│   ├── motor_control.cpp
│   ├── encoder.cpp
│   ├── kinematics.cpp
│
├── config
│   ├── robot_params.h
│   ├── pin_config.h
│
├── platformio.ini
│
└── README.md
```

Each part has a specific role in the robot control system.

# 3. Main Firmware Code

The main program is:

```bash
main.cpp
```

This is the entry point of the firmware.

Responsibilities of this file:

Initialize micro-ROS communication

Initialize motors

Initialize encoders

Receive /cmd_vel

Control wheel speed

Publish /odom

Typical structure:
```bash
void setup()
{
    init_micro_ros();
    init_motor_driver();
    init_encoder();
}

void loop()
{
    read_cmd_vel();
    compute_wheel_speed();
    update_motor_pwm();
    publish_odometry();
}
```
```bash
Function                   Explanation
Function	    Purpose
setup()	            Initialize ROS2 and hardware
loop()	            Main control loop
cmd_vel callback    Receive velocity command
publish_odometry()  Send robot position to ROS2
```

# 4. Configuration Files

Configuration files define robot hardware parameters.
```bash
robot_params.h
```

Defines robot physical parameters.

Example:
```bash
#define WHEEL_RADIUS 0.075
#define TRACK_WIDTH 0.327
#define ENCODER_RESOLUTION 3200
```
These parameters are used for odometry calculations.

Differential drive equations:
```bash
v = (v_left + v_right) / 2
ω = (v_right - v_left) / track_width
```
Where:
```bash
v = linear velocity
ω = angular velocity
```

# pin_config.h

Defines microcontroller pin assignments.

Example:
```bash
#define MOTOR_LEFT_PWM 5
#define MOTOR_RIGHT_PWM 6

#define ENCODER_LEFT_A 2
#define ENCODER_RIGHT_A 3
```

# 5. Motor Control Module

File:
```bash
motor_control.cpp
```
Purpose:

Convert velocity commands into motor PWM signals.

Control pipeline:
```bash
cmd_vel
   │
   ▼
Wheel velocity
   │
   ▼
PWM duty cycle
   │
   ▼
Motor Driver
```

The module typically includes:

Direction control

PWM generation

Motor speed control


# 6. Encoder Module


Responsibilities:

Read encoder ticks

Compute wheel speed

Update robot odometry

Encoder calculation:
```bash
distance = ticks / encoder_resolution * wheel_circumference
```
Where:
```bash
wheel_circumference = 2πr
```

# 7. Kinematics Module

This module converts robot velocity into wheel velocities.

Input:

cmd_vel

Output:

left wheel speed
right wheel speed

Differential drive equations:
```bash
v_left  = v - ω * L/2
v_right = v + ω * L/2
```
Where
```bash
v = linear velocity  
ω = angular velocity  
L = wheel distance
```

# 8. Running the System
Step 1 — Start micro-ROS Agent

Run on the ROS2 computer:
```bash
ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyUSB0
```

Step 2 — Upload Firmware

Upload firmware to the microcontroller using PlatformIO or Arduino IDE.

After uploading, the microcontroller will automatically connect to ROS2 through the micro-ROS agent.

# 9. Controlling the Robot

You can control the robot using keyboard teleoperation.

Run:
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```
This publishes velocity commands to:
```bash
/cmd_vel
```
Example velocity command:

linear.x
angular.z

These commands are received by the microcontroller and converted to motor speed.

# 10.Checking Robot Odometry

The robot publishes odometry data to:
```bash
/odom
```
Check using:
```bash
ros2 topic echo /odom
```
Example output:

pose
twist
frame_id: odom

This information can be used by navigation systems such as SLAM or Nav2.

# 11. Microcontroller Comparison

This project can run on multiple microcontrollers.

Comparison between Arduino Mega, ESP32, and Teensy 4.1:

| Feature | Arduino Mega | ESP32 | Teensy 4.1 |
|--------|--------------|-------|------------|
| CPU | 8-bit AVR | 32-bit Xtensa | ARM Cortex-M7 |
| Clock Speed | 16 MHz | 240 MHz | 600 MHz |
| RAM | 8 KB | ~520 KB | 1 MB |
| Flash | 256 KB | ~4 MB | 8 MB |
| GPIO | 54 | ~34 | ~55 |
| WiFi | No | Yes | No |
| Bluetooth | No | Yes | No |
| USB Host | No | No | Yes |
| Typical Cost | Low | Low | Medium |

# 12. Advantages and Disadvantages
| Board | Advantages | Disadvantages |
|------|------------|--------------|
| **Arduino Mega** | - Very stable<br>- Large number of GPIO pins<br>- Easy for beginners<br>- Compatible with many shields | - Very slow CPU<br>- Very limited RAM<br>- No WiFi or Bluetooth<br>- Not suitable for complex robotics systems |
| **ESP32** | - Powerful CPU<br>- Built-in WiFi<br>- Built-in Bluetooth<br>- Large RAM<br>- Low cost | - 3.3V logic<br>- Slightly more complex setup<br>- Real-time timing less deterministic |
| **Teensy 4.1** | - Extremely fast CPU (600 MHz)<br>- Large RAM<br>- Excellent for real-time control<br>- High-performance USB | - No built-in WiFi<br>- Higher cost<br>- 3.3V logic |


# 13. Recommended Usage
| Application | Recommended Board |
|-------------|------------------|
| Basic robot control | Arduino Mega |
| micro-ROS integration | ESP32 |
| High-performance robotics | Teensy 4.1 |

---
### For most ROS2 mobile robot projects, ESP32 provides the best balance between performance, cost, and connectivity.
---