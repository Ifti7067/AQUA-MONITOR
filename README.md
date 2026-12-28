# AQUA MONITOR
### An IoT-Based Multi-Parameter Water Quality Monitoring and Assessment System for Aquaculture

<p align="center">
  <img src="docs/images/deployment/completed-system.jpg" alt="AQUA MONITOR Complete System" width="750">
</p>

<p align="center">
  <strong>Real-Time Water Quality Monitoring | IoT | ESP32-S3 | Embedded Systems</strong>
</p>

---

## 1. Project Overview

**AQUA MONITOR** is an IoT-based water quality monitoring and assessment system developed for aquaculture applications. The system monitors four important water quality parameters: pH, turbidity, Total Dissolved Solids (TDS), and temperature.

Built around the **ESP32-S3 microcontroller**, the system integrates multiple sensors to collect and process water quality measurements. The processed readings are presented through an OLED display and a responsive web-based dashboard.

The ESP32-S3 creates its own Wi-Fi access point, allowing users to access the monitoring dashboard through a smartphone, tablet, or computer without requiring an external internet connection.

The project focuses on affordable hardware integration, real-time data acquisition, sensor calibration, temperature compensation, and accessible water quality assessment.

## 2. Project Objectives

- Develop a low-cost IoT-based water quality monitoring system.
- Monitor multiple water quality parameters in real time.
- Integrate different sensors with an ESP32-S3 microcontroller.
- Implement sensor calibration and temperature compensation.
- Display essential measurements through an OLED display.
- Develop a responsive web-based monitoring dashboard.
- Enable local wireless monitoring without external internet connectivity.
- Provide an accessible platform for observing water quality conditions.

## 3. Key Features

| Feature | Description |
|---|---|
| Multi-Parameter Monitoring | Measures pH, turbidity, TDS, and temperature. |
| Real-Time Data Acquisition | Continuously collects and processes sensor readings. |
| Wi-Fi Access Point | Creates a local wireless network using ESP32-S3. |
| Web-Based Dashboard | Provides browser-based monitoring and system controls. |
| OLED Display | Displays essential sensor readings locally. |
| Sensor Calibration | Supports pH, Turbidity, Temperature and TDS calibration. |
| Temperature Compensation | Applies temperature compensation to TDS measurements. |
| Analytics | Provides visual summaries of sensor measurements. |
| Historical Readings | Displays measurement history during the dashboard session. |
| Persistent Configuration | Stores calibration and settings in ESP32 non-volatile storage. |
| USB Serial Communication | Supports dashboard communication through the Web Serial API. |

## 4. Hardware Components

The system consists of the following major hardware components:

| Component | Function |
|---|---|
| ESP32-S3 Development Board | Main microcontroller and processing unit |
| pH Sensor Module | Measures the pH level of water |
| Turbidity Sensor Module | Measures water turbidity |
| TDS Sensor Module | Measures total dissolved solids |
| DS18B20 Temperature Sensor | Measures water temperature |
| SH1106 OLED Display | Displays sensor measurements |
| Power Supply | Provides power to the system |
| Custom Enclosure / Floating Structure | Supports physical deployment |

### Hardware Components Gallery

<p align="center">
  <img src="docs/images/hardware/esp32-s3-board.jpeg" alt="ESP32-S3 Development Board" width="350">
  <br>
  <em>ESP32-S3 Development Board</em>
</p>

<p align="center">
  <img src="docs/images/hardware/ph-sensor-module.jpeg" alt="pH Sensor Module" width="300">
  <br>
  <em>pH Sensor Module</em>
</p>

<p align="center">
  <img src="docs/images/hardware/tds-sensor.jpg" alt="TDS Sensor Module" width="300">
  <br>
  <em>TDS Sensor Module</em>
</p>

<p align="center">
  <img src="docs/images/hardware/oled-display.jpeg" alt="OLED Display" width="300">
  <br>
  <em>OLED Display</em>
</p>

## 5. Sensor Pin Configuration

The following GPIO configuration is used in the ESP32-S3 firmware.

| Sensor / Module | ESP32-S3 GPIO |
|---|---|
| pH Sensor | GPIO 4 |
| Turbidity Sensor | GPIO 5 |
| TDS Sensor | GPIO 6 |
| DS18B20 Temperature Sensor | GPIO 7 |
| OLED SDA | GPIO 8 |
| OLED SCL | GPIO 9 |

**Hardware note:** Ensure that all sensor connections are correct and that analog sensor output voltages remain within the ESP32-S3 ADC input voltage limits.

## 6. System Architecture

AQUA MONITOR follows a sensor-to-microcontroller-to-interface architecture.

```text
                 WATER SOURCE
                      |
                      v
          +-------------------------+
          |     SENSOR MODULES      |
          |-------------------------|
          |  pH Sensor              |
          |  Turbidity Sensor       |
          |  TDS Sensor             |
          |  Temperature Sensor     |
          +-------------------------+
                      |
                      v
          +-------------------------+
          |        ESP32-S3         |
          |-------------------------|
          |  Data Acquisition       |
          |  Signal Processing      |
          |  Sensor Calibration     |
          |  Temperature Compensation|
          |  Water Quality Assessment|
          +-------------------------+
                      |
              +-------+-------+
              |               |
              v               v
       +-------------+  +----------------+
       | OLED Display|  | Wi-Fi Access   |
       |             |  | Point          |
       +-------------+  +----------------+
                              |
                              v
                     +------------------+
                     |  Web Dashboard   |
                     |------------------|
                     | Live Monitoring  |
                     | Analytics        |
                     | Calibration      |
                     | History          |
                     | Settings         |
                     +------------------+
```

## 7. Software and Technologies

| Technology | Purpose |
|---|---|
| C++ | Embedded firmware development |
| Arduino Framework | ESP32-S3 programming |
| ESP32-S3 | Embedded processing and Wi-Fi connectivity |
| HTML | Web dashboard structure |
| CSS | Dashboard styling |
| JavaScript | Dashboard functionality |
| Python | Dashboard header generation |
| Web Serial API | USB serial communication |
| Wi-Fi Access Point | Local wireless connectivity |
| Arduino Preferences | Persistent configuration storage |

### Main Firmware Libraries

- Adafruit GFX Library
- Adafruit SH110X
- OneWire
- DallasTemperature
- ESP32 Arduino Core libraries

## 8. Web-Based Monitoring Dashboard

AQUA MONITOR includes a browser-based dashboard hosted directly on the ESP32-S3.

The dashboard provides the following sections:

| Dashboard Section | Description |
|---|---|
| Dashboard | Displays current water quality measurements. |
| Analytics | Presents visual summaries of sensor readings. |
| Calibration | Provides sensor calibration controls. |
| History | Displays recorded readings during the dashboard session. |
| Settings | Provides system configuration options. |

### Dashboard Screenshots

<p align="center">
  <img src="docs/screenshots/live/dashboard.png" alt="AQUA MONITOR Live Dashboard" width="750">
  <br>
  <em>Live Monitoring Dashboard</em>
</p>

<p align="center">
  <img src="docs/screenshots/live/analytics.png" alt="AQUA MONITOR Analytics" width="750">
  <br>
  <em>Analytics Interface</em>
</p>

<p align="center">
  <img src="docs/screenshots/live/history.png" alt="AQUA MONITOR History" width="750">
  <br>
  <em>Historical Readings</em>
</p>

<p align="center">
  <img src="docs/screenshots/live/settings.png" alt="AQUA MONITOR Settings" width="750">
  <br>
  <em>System Settings</em>
</p>

## 9. Getting Started

### Hardware Requirements

- ESP32-S3 development board
- pH sensor module
- Turbidity sensor module
- TDS sensor module
- DS18B20 temperature sensor
- SH1106 OLED display
- USB data cable
- Appropriate power supply and connecting wires

### Software Requirements

- Arduino IDE
- ESP32 Arduino Core 3.0.0 or newer
- Required Arduino libraries
- Python 3 (for regenerating the dashboard header)

### Step 1: Clone the Repository

git clone https://github.com/Ifti7067/AQUA-MONITOR.git
Navigate to the project directory:

cd AQUA-MONITOR

### Step 2: Install Required Libraries

Install the following libraries using the Arduino IDE Library Manager:

1. Adafruit GFX Library
2. Adafruit SH110X
3. OneWire
4. DallasTemperature

### Step 3: Open the Firmware

Open the following file in Arduino IDE:

firmware/WaterQualityMonitor/WaterQualityMonitor.ino

Make sure that `web_ui.h` is located in the same directory as the main firmware file.

### Step 4: Configure the ESP32-S3

Select the following board configuration in Arduino IDE:

| Setting | Value |
|---|---|
| Board | ESP32S3 Dev Module |
| USB CDC On Boot | Enabled |
| USB Mode | Hardware CDC and JTAG |
| Upload Mode | UART0 / Hardware CDC |
| Serial Monitor Baud Rate | 115200 |

Connect the ESP32-S3 to your computer and upload the firmware.

### Step 5: Access the Web Dashboard

After successfully uploading the firmware:

1. Power on the ESP32-S3.
2. Open the Wi-Fi settings on your smartphone or computer.
3. Connect to the AQUA MONITOR Wi-Fi access point.
4. Open a web browser.
5. Navigate to the following address:

http://192.168.4.1/

The dashboard should now be accessible through the local network.

### Default Wi-Fi Credentials

| Parameter | Value |
|---|---|
| Wi-Fi SSID | `AquaMonitor` |
| Wi-Fi Password | `Aqua12345` |
| Dashboard IP | `192.168.4.1` |

**Security note:** These are the default credentials defined in the firmware. Change the password before deploying the system in a shared environment.

## 10. Dashboard Source Generation

The web dashboard is maintained separately from the embedded firmware.

The main dashboard source file is:

web/index.html

The ESP32-S3 firmware uses a generated C++ header file:

firmware/WaterQualityMonitor/web_ui.h

To keep these files synchronized, the repository includes a Python utility:

tools/make_web_ui.py

Whenever changes are made to the dashboard, regenerate the embedded header by executing:

python tools/make_web_ui.py

The script converts the HTML dashboard into a C++ header that can be included directly in the ESP32-S3 firmware.

**Important:** Avoid editing `web_ui.h` manually. Make dashboard modifications in `web/index.html` and regenerate the header using the Python script.

## 11. Repository Structure

AQUA-MONITOR/
│
├── .vscode/
│   ├── c_cpp_properties.json
│   ├── settings.json
│   └── tasks.json
│
├── docs/
│   ├── images/
│   │   ├── deployment/
│   │   └── hardware/
│   │
│   ├── screenshots/
│   │   ├── live/
│   │   └── offline/
│   │
│   └── video/
│       └── project-demo.mp4
│
├── firmware/
│   └── WaterQualityMonitor/
│       ├── WaterQualityMonitor.ino
│       └── web_ui.h
│
├── tools/
│   └── make_web_ui.py
│
├── web/
│   └── index.html
│
└── README.md

## 12. Project Demonstration

A demonstration video showcasing the developed AQUA MONITOR system is available below.

**[Watch the AQUA MONITOR Project Demonstration](docs/video/project-demo.mp4)**

The demonstration presents the developed hardware and its monitoring interface.

## 13. Future Improvements

Potential future improvements include:

- Integration of additional water quality sensors.
- Improved calibration using laboratory-grade reference instruments.
- Extended long-term data logging and analysis.
- Cloud-based monitoring and remote access.
- Automated alerts for abnormal water conditions.
- Evaluation using different types of water samples.
- Improvements to enclosure design and deployment reliability.

## 14. Academic Information

| Item | Details |
|---|---|
| Project Name | AQUA MONITOR |
| Course | Microprocessor and Embedded Design System |
| University | American International University-Bangladesh (AIUB) |
| Department | Computer Science and Engineering (CSE) |
| Section | H |
| Project Category | IoT and Embedded Systems |
| Microcontroller | ESP32-S3 |

## 15. Project Team

Developed as an academic group project at American International University-Bangladesh.

| Team Member | Role |
|---|---|
| Kazi Iftakharul Hasan | Team Lead |
| Md. Istiak Ahmed Onim | Team Member |
| Md. Mahir Shahriar | Team Member |
| Sadia Afrin Laboni | Team Member |


## 16. Project Supervisor

**Md. Shaoran Sayem**  
Lecturer  
Department of Electrical and Electronic Engineering (EEE)  
American International University-Bangladesh (AIUB)

## 17. Acknowledgment

We would like to express our sincere gratitude to our project supervisor, **Md. Shaoran Sayem, Lecturer, Department of Electrical and Electronic Engineering (EEE), American International University-Bangladesh**, for his valuable guidance, suggestions, and support throughout the development of AQUA MONITOR.

We also acknowledge the support of American International University-Bangladesh in providing the academic environment and resources necessary for this project.


<p align="center">
  <strong>AQUA MONITOR</strong><br>
  Smart Monitoring for Better Aquaculture
  <br><br>
  Developed at American International University-Bangladesh (AIUB)
</p>
