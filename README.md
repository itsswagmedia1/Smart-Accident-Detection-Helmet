# Smart-Accident-Detection-Helmet
# 🪖 Smart Accident Detection Helmet

An IoT-based Smart Helmet designed to improve rider safety by automatically detecting accidents and instantly sharing the rider's live GPS location with emergency contacts.

The system combines an ESP32, MPU6050 motion sensor, NEO-6M GPS module, Blynk IoT platform, and Traccar GPS tracking server to create a real-time accident monitoring solution.

---

## 🚀 Problem Statement

Road accidents are one of the leading causes of fatalities worldwide.

In many cases, injured riders are unable to call for help immediately after an accident, resulting in delayed medical assistance.

This project aims to reduce emergency response time by automatically detecting severe impacts and instantly transmitting the rider's location to predefined contacts.

---

## 💡 Solution

The Smart Helmet continuously monitors acceleration data using an MPU6050 sensor.

When a high-impact collision is detected:

✅ Accident is automatically identified

✅ GPS location is fetched

✅ Emergency alert is sent through Blynk

✅ Live coordinates are shared using Google Maps

✅ Location is uploaded to Traccar for real-time tracking

---

## 📷 Project Images

### Smart Helmet Prototype

Add project images here:

```text
images/helmet.jpg
```

### Hardware Setup

```text
images/prototype.jpg
```

---

## 🛠 Hardware Components

| Component      | Purpose                      |
| -------------- | ---------------------------- |
| ESP32          | Main Controller              |
| MPU6050        | Accident Detection Sensor    |
| NEO-6M GPS     | Location Tracking            |
| Blynk IoT      | Emergency Alert Platform     |
| Traccar Server | Live GPS Monitoring          |
| Battery Pack   | Portable Power Supply        |
| Helmet         | Safety Equipment Integration |

---

## ⚙ System Architecture

```text
MPU6050 Sensor
       │
       ▼
     ESP32
       │
 ┌─────┴─────┐
 ▼           ▼

GPS       WiFi Module
Module         │
 │             │
 ▼             ▼

Location    Blynk Cloud
Tracking        │
 │              ▼
 ▼        Emergency Alert

Traccar Server
       │
       ▼
 Real-Time Tracking
```

---

## 🔌 Hardware Connections

### MPU6050

| MPU6050 | ESP32   |
| ------- | ------- |
| VCC     | 3.3V    |
| GND     | GND     |
| SDA     | GPIO 21 |
| SCL     | GPIO 22 |

### NEO-6M GPS

| GPS Module | ESP32   |
| ---------- | ------- |
| VCC        | 3.3V    |
| GND        | GND     |
| TX         | GPIO 16 |
| RX         | GPIO 17 |

---

## 🧠 Working Principle

The MPU6050 continuously measures acceleration in three dimensions.

The acceleration magnitude is calculated using:

```math
A = √(Ax² + Ay² + Az²)
```

Under normal conditions:

```text
≈ 9.8 m/s² (1G)
```

When a sudden impact occurs:

```text
Acceleration > 30 m/s²
```

The system considers this a possible accident.

The ESP32 then:

1. Reads GPS coordinates
2. Creates Google Maps link
3. Sends emergency notification
4. Uploads coordinates to Traccar

---

## 📡 Features

### Accident Detection

Detects sudden impacts using MPU6050.

### GPS Tracking

Provides real-time rider location.

### Emergency Alerts

Automatically sends alerts through Blynk.

### Google Maps Integration

Shares direct location links.

### Live Monitoring

Tracks helmet position using Traccar.

### Wireless Connectivity

Uses ESP32 WiFi capabilities.

---

## 📊 Key Technologies

* Embedded Systems
* IoT
* GPS Tracking
* Sensor Fusion
* Wireless Communication
* Real-Time Monitoring
* Safety Systems

---

## 🧪 Testing

### Test Cases Performed

✅ Impact Detection Test

✅ GPS Location Acquisition

✅ WiFi Connectivity Test

✅ Emergency Alert Trigger

✅ Traccar Data Upload

✅ Real-Time Location Tracking

---

## 📈 Future Improvements

* GSM-based alerts for areas without WiFi
* Fall detection using Machine Learning
* Voice-based SOS activation
* Mobile Application Integration
* Cloud Dashboard Analytics
* Crash Severity Classification

---

## 🎯 Results

Successfully developed an IoT-enabled Smart Helmet capable of:

* Detecting accident events
* Tracking rider location
* Sending emergency alerts
* Providing real-time monitoring

The system demonstrates how low-cost embedded hardware can be used to improve road safety and emergency response.

---

## 👨‍💻 Developer

**Tejas Sanjay Sonone**

Electronics Engineering Student

Interests:

* Embedded Systems
* IoT
* Drone Development
* Robotics
* Artificial Intelligence

---

## ⭐ Project Summary

Designed and developed an IoT-based Smart Accident Detection Helmet using ESP32, MPU6050, GPS, Blynk, and Traccar. The system automatically detects high-impact accidents, obtains live GPS coordinates, and sends emergency notifications with location details, helping reduce response time during critical situations.
