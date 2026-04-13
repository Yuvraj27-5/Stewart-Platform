# Stewart Platform Simulation 🚀

![Stewart Platform](https://user-images.githubusercontent.com/110429424/236367485-5a0f2e46-17ea-44dc-a7d6-048d4344a79d.gif)

## 📌 Overview
The Stewart Platform is a parallel manipulator with six degrees of freedom (6-DOF), capable of precise motion in 3 translational and 3 rotational directions.  
This project focuses on modeling, simulation, and control of the platform using computational methods.

---

## 🎯 Objectives
- Model the kinematics of a Stewart Platform  
- Simulate motion using physics-based environment  
- Analyze actuator behavior and control strategies  
- Understand real-world applications like flight simulators and robotics  

---

## 🛠️ Technologies Used
- Python  
- PyBullet Physics Engine  
- Numerical Computation  
- Basic Control System Concepts  

---

## ⚙️ Key Concepts

### 🔹 Inverse Kinematics
- Computes actuator lengths for a desired position  
- Based on translation and rotation vectors  

### 🔹 Degrees of Freedom
- 3 Translational (X, Y, Z)  
- 3 Rotational (Roll, Pitch, Yaw)  

---

## 🧮 Core Equation
Leg length calculation:

\[
l = T + H + P \cdot R(\theta) - B
\]

Where:
- \(T\): Translation vector  
- \(R(\theta)\): Rotation matrix  
- \(B, P\): Base and platform anchor points  

---

## 🔩 Actuation System
- Six linear actuators  
- Controlled using PWM signals  
- Lead screw mechanism converts rotation → linear motion  

---

## 🧪 Simulation Results

### Test 1: RPR 3DOF Motion
- Yaw: 30°  
- Pitch: 20°  
- Roll: 15°  

### Test 2: Sequential Motion
- Smooth return to home position  

### Test 3: Spiral Trajectory
- Custom motion using Python scripts  
- Demonstrates precision and flexibility  

---

## 📊 Applications
- Flight simulators  
- Robotics platforms  
- Spacecraft docking systems  
- Virtual reality motion systems  

---

## 📈 Conclusion
- Successfully simulated platform motion using PyBullet  
- Achieved stable and accurate actuator control  
- Demonstrates potential for real-world aerospace and robotics applications  

---

## 🔗 Future Improvements
- Implement real-time control using MATLAB/Simulink  
- Improve accuracy with advanced control algorithms  
- Hardware implementation  

---

## 👨‍💻 Author
Yuvraj  
