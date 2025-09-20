# Smart Ultrasonic Distance Scale with Arduino

Measure distances in **real-time** using an HC-SR04 ultrasonic sensor and display them on a crisp OLED screen using Arduino Nano.  
Includes a **dynamic bar graph visualization** for better understanding.  

---

## ✨ Features
- 📏 Distance measurement in **cm** and **inches**
- 📊 Real-time **bar graph visualization**
- 🔄 Noise reduction using **moving average**
- 🎯 Beginner-friendly and easy to build
- 🛠️ Scalable with **JUSTWAY prototyping & manufacturing**

---

## 🛒 Components Required
- Arduino Nano R3 × 1  
- HC-SR04 Ultrasonic Sensor × 1  
- OLED Display 0.96"/1.12" (SH1106 I2C) × 1  
- Jumper Wires × 1  
- USB Cable for Arduino Nano  

---

## 🔌 Circuit Connections
**Ultrasonic Sensor → Arduino Nano**
- VCC → 5V  
- GND → GND  
- TRIG → D9  
- ECHO → D10  

**OLED Display (I2C) → Arduino Nano**
- VCC → 5V  
- GND → GND  
- SCL → A5  
- SDA → A4  

![Circuit Diagram](docs/circuit_diagram.png)

---

## 💻 Code
The Arduino sketch is available in [src/ultrasonic_oled.ino](src/ultrasonic_oled.ino).

Key features:
- `measureDistanceCm()` → Triggers & reads echo  
- `avgDistanceCm()` → Stable average from multiple samples  
- `drawBar()` → Dynamic OLED bar graph  

---

## 🎥 Demo
[Watch Video Demo](#)  

---

## 🚀 Taking It Further with JUSTWAY
Want to build an enclosure or scale this prototype?  
Check out **JUSTWAY** for 3D printing, CNC machining, and injection molding.  

---

## 📜 License
This project is licensed under the **GPL-3.0 License**.  
See the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author
**Rohan Barnwal**  
Published: September 17, 2025
