# 🦴 Development of a Bone Implant
### A Mechanically Optimized Solution for Affordable Orthopaedic Care

---

## 👩‍🔬 Project Overview

This project focuses on the **development of an affordable internal bone-lengthening implant** designed to aid **limb lengthening through distraction osteogenesis**.  
Unlike traditional external fixators, which cause discomfort, infection, and long recovery times, this system uses an **internal, motor-driven mechanism** to achieve gradual bone elongation — making it both **cost-effective** and **patient-friendly**.

---

## 🧑‍💻 Project Team

| Name | Roll No. | Role |
|------|-----------|------|
| **Rajeev Kumar** | 2022MEB1335 | Design and Control System |
| **Siddharth Goyal** | 2022MEB1346 | Mechanical Modeling and Simulation |
| **Supervisor:** Dr. Jitendra Prasad | IIT Ropar | Guidance and Review |

---

## 🩻 What is Limb Lengthening?

**Limb lengthening** is a surgical process based on **distraction osteogenesis**, where a bone is cut and gradually separated to stimulate **new bone tissue growth**.  
The process involves:
1. **Osteotomy** – surgically cutting the bone.
2. **Distraction Phase** – gradual pulling apart of the bone segments.
3. **Consolidation Phase** – new bone forms and hardens in the gap.

---

## 🧩 Problem Statement

Existing internal limb-lengthening systems such as **Fitbone** and **Precice Nail** are:
- Highly **expensive** due to advanced materials and electronics.
- Require **specialized surgical expertise**.
- **Inaccessible** in developing regions.

### Project Goal:
> Develop an affordable internal limb-lengthening implant using a **motor-driven actuator**, **planetary gear system**, and **lead screw mechanism** — capable of controlled and precise bone distraction.

---

## ⚙️ Methodology

### 🔸 System Architecture
- **Motor:** 6V DC motor with Hall-effect encoder for feedback.  
- **Gear Reduction:** Three-stage planetary gear system (166.375:1 ratio) to amplify torque.  
- **Linear Motion:** Lead screw (1.25 mm pitch) converts rotary to linear displacement.  
- **Control System:** Arduino-based **closed-loop PID** control for precision.  
- **Manufacturing:** Additive manufacturing (3D printing, LBM) for prototype fabrication.

---

## 🧠 Working Mechanism

1. **Motor + Encoder:**  
   - 6V DC motor (260 RPM) with Hall-effect encoder provides feedback for speed and position.

2. **Planetary Gear System:**  
   - Comprises **sun (12 teeth)**, **planet (18 teeth)**, and **ring (54 teeth)** gears.  
   - Reduces motor RPM and increases torque.

3. **Lead Screw Mechanism:**  
   - Converts rotation into linear movement with **1.25 mm/rev pitch**.  
   - Enables fine bone distraction control at **~0.3 mm / 2 min** using PID tuning.

4. **Control Loop (PID):**  
   - Uses real-time encoder feedback to achieve accurate position control.  
   - Arduino UNO runs PID algorithm to adjust PWM signals to motor via L298N driver.

---

## 🔌 Electronics and Control System

| Component | Function |
|------------|-----------|
| **Arduino UNO** | Executes PID control logic and encoder feedback processing |
| **L298N Motor Driver** | Controls motor direction and power (H-Bridge configuration) |
| **Hall-effect Encoder** | Provides position feedback (40,500 pulses per revolution) |
| **DC Motor (6V)** | Drives the gear mechanism |
| **Power Supply** | Provides regulated voltage to all components |

### PID Algorithm Overview:
```cpp
error = desired_position - current_position;
integral += error * dt;
derivative = (error - previous_error) / dt;
output = Kp * error + Ki * integral + Kd * derivative;
motorPWM = constrain(output, 0, 255);
