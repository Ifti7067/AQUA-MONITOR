# 🌊 AQUA-MONITOR
### An ESP32-S3-Based IoT Water Quality Monitoring System

**Real-Time Water Quality Monitoring Using Embedded Systems and IoT**

An ESP32-S3-based IoT water quality monitoring system for real-time measurement of pH, Total Dissolved Solids (TDS), turbidity, and temperature through an integrated OLED display and web-based monitoring dashboard.


## 📌 Overview

**AQUA MONITOR** is an IoT-based water quality monitoring system developed using the ESP32-S3 microcontroller. The system measures and monitors essential water quality parameters in real time using multiple sensors.

The project integrates embedded systems, sensor interfacing, analog signal acquisition, data processing, and a web-based monitoring interface to provide an accessible solution for observing water quality conditions.

The system monitors four key parameters:

- **pH:** Measures the acidity or alkalinity of water.
- **TDS:** Estimates the total dissolved solids concentration.
- **Turbidity:** Measures water cloudiness.
- **Temperature:** Monitors water temperature using a DS18B20 sensor.

The collected measurements are processed by the ESP32-S3 and displayed through an OLED screen and a locally hosted web dashboard.

## 🎯 Project Objectives

- Develop a low-cost embedded water quality monitoring system.
- Integrate multiple environmental sensors with an ESP32-S3.
- Implement real-time sensor data acquisition and processing.
- Provide a web-based interface for monitoring measurements.
- Implement sensor calibration mechanisms.
- Design a portable and practical monitoring prototype.

## ⚙️ Hardware Components

| Component | Purpose |
|---|---|
| ESP32-S3 | Main microcontroller |
| pH Sensor | Measures water pH |
| TDS Sensor | Estimates dissolved solids |
| Turbidity Sensor | Measures water turbidity |
| DS18B20 | Measures water temperature |
| SH1106 OLED (128×64) | Displays sensor readings |
| 4.7 kΩ Resistor | DS18B20 pull-up resistor |
| Power Supply | Powers the embedded system |

## 🔌 Pin Configuration

| Component | ESP32-S3 GPIO |
|---|---|
| pH Sensor | GPIO 4 |
| Turbidity Sensor | GPIO 5 |
| TDS Sensor | GPIO 6 |
| DS18B20 | GPIO 7 |
| OLED SDA | GPIO 8 |
| OLED SCL | GPIO 9 |

## ✨ Key Features

### 1. Real-Time Monitoring
Continuously collects sensor readings and processes water quality measurements.

### 2. Multi-Sensor Integration
Integrates four different sensors to monitor important water quality parameters.

### 3. Sensor Calibration
Includes calibration mechanisms for pH and TDS measurements to improve measurement reliability.

### 4. Temperature Compensation
Uses temperature measurements in the TDS calculation process.

### 5. OLED Display
Provides local access to sensor readings through an integrated OLED display.

### 6. Web-Based Dashboard
Hosts a local monitoring dashboard through the ESP32-S3 access point.

### 7. Data Visualization
Displays sensor readings and measurement history through the web interface.

### 8. Portable Design
Designed with a compact enclosure and floating buoy/ring concept.

## 🖥️ Software Architecture

The system consists of three major components:

1. **Sensor Layer:** Collects analog and digital measurements from the connected sensors.
2. **Processing Layer:** Performs sensor reading acquisition, filtering, calibration, and measurement calculations.
3. **Presentation Layer:** Displays processed measurements through the OLED and web dashboard.

## 📂 Project Structure

```text
AQUA-MONITOR/
│
├── README.md
│
├── firmware/
│   └── WaterQualityMonitor/
│       ├── WaterQualityMonitor.ino
│       └── web_ui.h
│
├── web/
│   └── index.html
│
├── tools/
│   └── make_web_ui.py
│
├── images/
│   ├── project-overview.jpg
│   ├── hardware-setup.jpg
│   ├── dashboard.png
│   └── circuit-diagram.png
│
├── docs/
│   └── project-documentation.docx
│
└── LICENSE
```

*Note: The structure above represents the intended organization. Actual files may vary depending on the project version.*

## 🚀 Getting Started

### Requirements

- ESP32-S3 development board
- Arduino IDE
- ESP32 Arduino Core 3.0.0 or newer
- Required sensor modules
- USB cable
- Wi-Fi-enabled computer or smartphone

### Installation

**Step 1: Clone the Repository**

git clone https://github.com/YOUR_USERNAME/AQUA-MONITOR.git

Replace `YOUR_USERNAME` with your GitHub username.

**Step 2: Open the Firmware**

Navigate to:

firmware/WaterQualityMonitor/WaterQualityMonitor.ino

Open the `.ino` file using Arduino IDE.

**Step 3: Configure the Board**

Select the appropriate ESP32-S3 development board and configure the required upload settings.

**Step 4: Upload the Firmware**

Connect the ESP32-S3 to your computer and upload the firmware.

**Step 5: Connect to the Device**

After successful initialization, connect to the device's Wi-Fi access point:

SSID: AQUA MONITOR
IP Address: 192.168.4.1

**Step 6: Open the Dashboard**

Open the following address in your browser:

http://192.168.4.1

You can now monitor the sensor measurements through the local web dashboard.

## 📊 Monitoring Parameters

| Parameter | Measurement |
|---|---|
| pH | Acidity / Alkalinity |
| TDS | Parts Per Million (ppm) |
| Turbidity | NTU |
| Temperature | Degrees Celsius (°C) |

**Note:** Measurement accuracy depends on sensor characteristics, calibration quality, and experimental conditions. This system is a prototype and should not be treated as a certified water safety testing instrument.

## 📸 Project Gallery

Project photographs and implementation screenshots will be added here.

### Hardware Prototype

![Hardware Prototype](images/hardware-setup.jpg)

### Web Dashboard

![Web Dashboard](images/dashboard.png)

## 🔬 Technologies Used

- Embedded C/C++
- ESP32-S3
- Arduino Framework
- Internet of Things (IoT)
- Sensor Interfacing
- Analog-to-Digital Conversion (ADC)
- HTML
- CSS
- JavaScript
- Wi-Fi Access Point
- Web-Based Monitoring

## 🔮 Future Improvements

- Integration of additional water quality sensors.
- Cloud-based data storage and remote monitoring.
- Historical data analysis and reporting.
- Improved sensor calibration and experimental validation.
- Automated water quality assessment.
- Machine learning-based water quality classification.

## 🎓 Academic Information

| Information | Details |
|---|---|
| Project Name | AQUA MONITOR |
| Course | Microprocessor and Embedded Design System |
| University | American International University-Bangladesh (AIUB) |
| Section | H |
| Project Type | Academic Embedded Systems Project |

## 👥 Project Team

- **Kazi Iftakharul Hasan** — Team Lead
- **Md. Istiak Ahmed Onim**
- **Md. Mahir Shahriar**
- **Sadia Afrin Laboni**
- **[Md Shaoran Sayem]**-Supervisor

## 📜 License

This project is intended for academic and educational purposes. Please refer to the repository's licensing information for usage and distribution terms.


<p align="center">
  Developed with ❤️ at American International University-Bangladesh (AIUB).
</p>
