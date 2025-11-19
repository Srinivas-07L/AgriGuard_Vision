# Autonomous Animal Intrusion Detection & Repelling Drone

This project is a low-cost, intelligent solution designed to protect farmlands from wild animal attacks (specifically elephants) using AI and IoT. Unlike expensive thermal camera systems, this project uses **TinyML (Edge Impulse)** running on an **ESP32-CAM** to detect animals and autonomously deploy a drone to scare them away.

* [cite_start]**Institute:** Sri Sairam College of Engineering [cite: 985]
* **Tech Stack:** ESP32, Edge Impulse (AI), LoRa/WiFi, Drone Flight Control.

---

## 🚀 Key Features
* [cite_start]**AI-Based Detection:** Uses a custom trained Edge Impulse model on ESP32-CAM to visually detect animals. [cite: 1572]
* [cite_start]**Night Vision:** Equipped with IR LEDs and PIR sensors for 24/7 monitoring. [cite: 978]
* [cite_start]**Autonomous Drone Response:** Upon detection, a drone flies to the coordinates and activates flashing lights and buzzers. [cite: 979, 980]
* [cite_start]**GSM Alerts:** Calls and SMS are sent immediately to the farmer via SIM800L. [cite: 981]
* [cite_start]**Cost-Effective:** Replaces expensive Raspberry Pi/Thermal setups with optimized ESP32 hardware. [cite: 976]

## 🛠️ Hardware Architecture

### [cite_start]1. Ground Detection Unit (The "Eye") [cite: 1419]
* **Controller:** ESP32-CAM (Runs the AI model)
* **Sensors:** PIR Motion Sensor, IR Night Vision LEDs
* **Comms:** LoRa/Wi-Fi Module (to talk to drone), SIM800L (to call farmer)
* **Power:** Solar + Li-ion Battery

### [cite_start]2. Drone Repellent Unit (The "Response") [cite: 1446]
* [cite_start]**Frame:** F450 Quadcopter Frame [cite: 1278]
* [cite_start]**Flight Controller:** Pixhawk / STM32 [cite: 1453]
* [cite_start]**Navigation:** Ublox NEO-6M GPS [cite: 1290]
* **Deterrents:** High-intensity Strobe LEDs, Loud Buzzer/Speaker

## 🧠 AI Implementation
Instead of using heavy processors like Raspberry Pi, this project utilizes **Edge Impulse** to train a lightweight Image Classification model.
* **Training:** Images of elephants and wild animals were collected and labeled.
* **Deployment:** The model was quantized and deployed as an Arduino C++ library to run efficiently on the ESP32-CAM.

## ⚙️ How It Works
1.  **Monitor:** ESP32-CAM & PIR sensor watch the field.
2.  **Detect:** If motion is verified, the AI model analyzes the image.
3.  **Alert:** If an animal is identified:
    * Coordinates are sent to the Drone via LoRa/WiFi.
    * A call is made to the farmer via GSM.
4.  [cite_start]**Action:** Drone flies to the spot, flashes lights, and makes noise to repel the animal. [cite: 1499]

---
*Submitted in partial fulfillment of the Bachelor of Engineering degree.*