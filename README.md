# 🦾 Leader–Follower Teleoperated Robotic Arm (SO-101)

A 6-DOF **leader–follower robotic arm system** capable of real-time teleoperation and motion replication using the Hugging Face LeRobot framework.

This project is based on the open-source design from SO-ARM100 GitHub Repository and demonstrates robotic teleoperation, kinematics, and real-time control.

---
images :- blob:https://web.whatsapp.com/784af5be-48cd-4774-a98a-09791c019aaf
          blob:https://web.whatsapp.com/ca274055-69c9-4b82-aee2-ba1e9caa2051


---

# 🎯 Objective

* Design a **leader–follower robotic system**
* Achieve **real-time motion replication**
* Implement **teleoperation using LeRobot**
* Explore **AI-based robotic learning**

---

# ⚙️ Features

* ✅ 6-DOF robotic arm
* ✅ Real-time teleoperation
* ✅ Leader–Follower synchronization
* ✅ Calibration & joint mapping
* ✅ Expandable to AI + Vision

---

# 🧰 Tech Stack

* Python
* Embedded Systems
* Serial Communication
* Robotics Kinematics
* LeRobot

---

# 🧱 Hardware Components

* STS3215 Servo Motors
* Motor Control Board
* Power Supply
* USB Interface
* 3D Printed Parts

---

# 🧾 STL & Design Files

All mechanical design files:

👉 SO-ARM100 GitHub Repository

---

# 💻 Complete Software Setup (Step-by-Step)

## 🟢 Step 1: Install Miniconda

Download and install Miniconda:

👉 [https://docs.conda.io/en/latest/miniconda.html](https://docs.conda.io/en/latest/miniconda.html)

---

## 🟢 Step 2: Create Conda Environment

```bash
conda create -n lerobot python=3.10 -y
conda activate lerobot
```

---

## 🟢 Step 3: Install System Dependencies (Ubuntu)

```bash
sudo apt update
sudo apt install -y git python3-pip build-essential cmake
```

---

## 🟢 Step 4: Clone LeRobot Repository

```bash
git clone https://github.com/huggingface/lerobot.git
cd lerobot
```

---

## 🟢 Step 5: Install LeRobot

```bash
pip install -e .
```

---

## 🟢 Step 6: Install Additional Dependencies

```bash
pip install numpy opencv-python pyserial matplotlib
```

---

## 🟢 Step 7: Servo Debug Software (Optional)

For Ubuntu:

```bash
git clone https://github.com/Kotakku/FT_SCServo_Debug_Qt.git
cd FT_SCServo_Debug_Qt
qmake .
make
```

---

## 🟢 Step 8: Connect Robot via USB

Check port:

```bash
ls /dev/ttyUSB*
```

Give permission:

```bash
sudo chmod 666 /dev/ttyUSB0
```

---

## 🟢 Step 9: Run Teleoperation

```bash
python examples/teleoperate.py
```

---

## 🟢 Step 10: Calibration

* Set all joints to **zero position**
* Align leader and follower arms
* Map joint angles correctly

---

# 🔧 Assembly Instructions

## 🟡 Follower Arm

* 6 × STS3215 motors
* Gear Ratio: **1 / 345**

---

## ⚫ Leader Arm

| Axis / Joint        | Motor ID | Gear Ratio |
| ------------------- | -------- | ---------- |
| Base / Shoulder Pan | 1        | 1 / 191    |
| Shoulder Lift       | 2        | 1 / 345    |
| Elbow Flex          | 3        | 1 / 191    |
| Wrist Flex          | 4        | 1 / 147    |
| Wrist Roll          | 5        | 1 / 147    |
| Gripper             | 6        | 1 / 147    |

---

## ⚙️ Assembly Steps

1. 3D print all parts (PLA+)
2. Mount base securely
3. Install motors (correct gear ratio)
4. Assemble joints (Base → Wrist → Gripper)
5. Connect wiring
6. Connect to PC
7. Perform calibration

---

# ⚠️ Troubleshooting & Errors

## ❌ MoveIt Crash

```
Segmentation fault
```

✔ Fix:

```bash
rm -rf build install log
colcon build
```

---

## ❌ Serial Port Issue

```bash
sudo chmod 666 /dev/ttyUSB0
```

---

## ❌ Servo Not Working

✔ Check:

* Wiring
* Power supply

---

## ❌ Wrong Motion

✔ Fix:

* Recalibrate
* Verify motor IDs

---

## ❌ Jitter Issue

✔ Fix:

* Stable power
* Add delay in code

---

# 🚀 Future Scope

* AI-based imitation learning
* Camera vision integration
* ROS2 + MoveIt control
* Autonomous robotics

---

# 🙌 Acknowledgment

* Hugging Face
* The Robot Studio

References 
Github link :-https://github.com/TheRobotStudio/SO-ARM100
Hugging Face:- https://huggingface.co/docs/lerobot/so101
---

# 👨‍💻 Author

**Mahesh K**
Robotics | AI | Industrial Automation



Just tell 👍
