# 🌾 Smart Farming Security System

<p align="center">
  <img src="https://img.shields.io/badge/Platform-ESP32-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Language-Arduino%20C++-00979D?style=for-the-badge" />
  <img src="https://img.shields.io/badge/WiFi-Access%20Point-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Storage-SPIFFS-orange?style=for-the-badge" />
</p>

<p align="center">
  <b>An ESP32-powered smart farm security system with real-time animal detection, buzzer alerts, LED warning, login protection, and a mobile-friendly web dashboard.</b>
</p>

---

## 📌 Overview

The **Smart Farming Security System** is an IoT-based security project designed to help monitor farm areas for possible animal intrusion or movement.

The system uses an **LDR sensor** to detect changes in light intensity. When the sensor value drops below a defined threshold, the ESP32 triggers a **buzzer**, turns on an **LED alert**, updates the web dashboard, and saves the event to local storage using **SPIFFS**.

The ESP32 works as a standalone **Wi-Fi Access Point**, meaning it does not need an internet connection or external router. Users can connect directly to the ESP32 Wi-Fi network and open the dashboard from a phone, laptop, or tablet.

---

## ✨ Key Features

- 📡 **ESP32 Standalone Wi-Fi Access Point**
- 🔐 **Login-Protected Web Dashboard**
- 🌗 **LDR-Based Detection System**
- 🚨 **Buzzer and LED Alert Output**
- 📊 **Real-Time Security Status Monitoring**
- 📝 **Activity Logs Stored in SPIFFS**
- 🧹 **Clear Logs Function**
- 🚪 **Logout Function**
- 📱 **Responsive Mobile-Friendly Interface**
- 🔁 **Automatic Status Refresh Every Second**
- 💾 **Stores Up to 50 Recent Log Entries**

---

## 🖥️ Web Dashboard Preview

The web dashboard provides a simple and clean interface for monitoring the system.

| Section | Description |
|---|---|
| **System Status** | Shows whether the farm area is secure or an animal/object has been detected |
| **Activity Logs** | Displays the most recent security events |
| **Clear Logs** | Removes saved activity logs |
| **Logout** | Ends the current dashboard session |

### Dashboard Status Indicators

| Status | Meaning |
|---|---|
| 🟢 **Area Secure** | No animal or object detected |
| 🔴 **Animal Detected** | Possible animal intrusion or obstruction detected |

---

## 🧰 Hardware Requirements

| Component | Quantity | Purpose |
|---|---:|---|
| ESP32 Development Board | 1 | Main controller and web server |
| LDR Sensor | 1 | Detects changes in light intensity |
| Resistor | 1 | Used with the LDR voltage divider |
| Buzzer | 1 | Provides audio alert |
| LED | 1 | Provides visual alert |
| LED Resistor | 1 | Protects the LED from excess current |
| Breadboard | 1 | Used for circuit prototyping |
| Jumper Wires | As needed | Used for wiring connections |

---

## 🔌 Pin Configuration

| Component | ESP32 GPIO Pin |
|---|---:|
| LDR Sensor | GPIO 34 |
| Buzzer | GPIO 26 |
| LED | GPIO 25 |

> GPIO 34 is an input-only pin on the ESP32, making it suitable for analog sensor readings.

---

## 📶 Default Wi-Fi Configuration

When the ESP32 starts, it creates its own Wi-Fi network.

```txt
SSID: FarmSecuritySystem
Password: 12345678
