# ESP32 3DOF Robot Arm Kit

<img src="images/3D_arm_kit.jpg" width="700">

A compact and educational **3 Degrees of Freedom (3DOF) Robot Arm Kit** powered by **ESP32** and servo motors.
The project is designed for robotics learning, embedded systems education, and beginner-level robotic manipulation experiments.

The robotic arm supports:

* Manual control
* Bluetooth wireless control
* Object gripping
* Multi-axis movement
* 3D printable modular design

---

# 🤖 Project Overview

This project demonstrates a lightweight robotic arm system using:

* ESP32 microcontroller
* Servo motor actuation
* Bluetooth communication
* 3D printed mechanical structure

The arm is designed as an educational robotics platform suitable for:

* STEM learning
* Robotics workshops
* Embedded systems practice
* Kinematics demonstrations
* Beginner automation projects

---

# ✨ Features

## 🦾 3DOF Movement

The robotic arm supports:

* Base rotation
* Arm elevation
* Gripper control

allowing basic pick-and-place operations.

---

## 📶 Bluetooth Wireless Control

The ESP32 enables wireless robot arm control through Bluetooth communication.

---

## 🎮 Manual Control Mode

The arm can also operate in direct/manual control mode for demonstrations and testing.

---

## 🖨 3D Printable Design

The entire structure is designed using compact 3D printable components.

---

## ⚡ Low Power Portable Design

The system is lightweight and can operate using portable battery power.

---

# 🛠 Hardware Used

| Component         | Description            |
| ----------------- | ---------------------- |
| ESP32             | Main controller        |
| SG90 Servo Motors | Precision arm movement |
| MG90S Servo       | Higher torque joint    |
| 3D Printed Parts  | Mechanical structure   |
| Battery Supply    | Portable operation     |
| Switch Module     | Power control          |

---

# 💻 Software Components

| File                   | Description                   |
| ---------------------- | ----------------------------- |
| `3D_Arm_Kit_ESP32.ino` | Main robot arm firmware       |
| `bluetooth.ino`        | Bluetooth communication logic |
| `manual.ino`           | Manual movement control       |

---

# 🖼 Robot Arm Prototype

## Physical Prototype

![Robot Arm](images/3D_arm_kit.jpg)

The prototype includes:

* Compact robotic manipulator
* Multi-servo articulation
* Mechanical gripper system
* Lightweight portable base
* ESP32 wireless control system

---

# 🎮 Control System

The robotic arm supports multiple operating modes:

## 📶 Bluetooth Mode

Wireless control through ESP32 Bluetooth communication.

## 🕹 Manual Mode

Direct movement testing and positioning control.

---

# 🦾 Degrees of Freedom

The robot arm includes:

| Joint         | Function              |
| ------------- | --------------------- |
| Base Servo    | Horizontal rotation   |
| Middle Joint  | Vertical arm movement |
| Gripper Servo | Object gripping       |

---

# ⚙ Mechanical Design

The arm uses:

* Servo-driven gear mechanisms
* Lightweight structural links
* Compact gripper assembly
* Modular mechanical layout

making it suitable for educational robotics environments.

---

# 🚀 How To Run

## 1️⃣ Upload Firmware

Upload the desired `.ino` file using:

* Arduino IDE
* PlatformIO

to the ESP32 board.

---

## 2️⃣ Power The System

Connect:

* USB power
  or
* External battery supply

---

## 3️⃣ Connect Through Bluetooth

* Pair with ESP32 Bluetooth
* Send movement commands
* Operate the robotic arm wirelessly

---

# 🧠 System Architecture

```text id="2l3ib8"
USER CONTROLLER
       ↓
BLUETOOTH COMMUNICATION
       ↓
ESP32 CONTROLLER
       ↓
SERVO MOTOR CONTROL
       ↓
ROBOTIC ARM MOVEMENT
```

---

# 📷 Recommended Repository Images

```text id="wn3a9i"
images/
├── 3D_arm_kit.jpg
├── internal_structure.jpg
├── arm_side_view.jpg
├── control_demo.jpg
├── exploded_view.png
└── wiring_diagram.png
```

---

# 🎓 Educational Applications

This project is suitable for:

* STEM robotics training
* Introductory robotics courses
* Embedded systems workshops
* Servo motor experiments
* Robotic kinematics demonstrations
* DIY maker projects

---

# 🔮 Future Improvements

* Inverse kinematics support
* Mobile app control
* WiFi-based control system
* Camera integration
* Object tracking
* AI-assisted manipulation
* Voice control
* ROS integration
* Motion recording/playback

---

# ⚠ Disclaimer

This project is intended for:

* Educational purposes
* Robotics learning
* Embedded systems experimentation
* DIY maker projects

Avoid overloading servo motors beyond rated torque limits.

---

# 👨‍💻 Author

Developed by **Fazle Elahi Tonmoy**

Fields of Interest:

* Robotics
* Embedded Systems
* Automation
* Mechatronics
* STEM Education

---

# 📄 License

This project is licensed under the MIT License.

```text id="n0r4wc"
MIT License © 2026 Fazle Elahi Tonmoy
```