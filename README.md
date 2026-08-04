# 🏭 Smart Factory Monitoring System

A real-time **IoT-based Smart Factory Monitoring System** designed to monitor and visualize industrial parameters across two different factory zones: **Node 1 – Production Line** and **Node 2 – Warehouse**.

The system uses embedded controllers, sensors, Ethernet/IoT communication, and a real-time dashboard to collect, transmit, and visualize factory environmental and operational data.

---

## 📌 Project Overview

The **Smart Factory Monitoring System** is designed to demonstrate how **IoT, Embedded Systems, Sensor Interfacing, and Real-Time Data Monitoring** can be integrated into an industrial environment.

The factory is divided into two monitoring nodes:

* **Node 1 – Production Line:** Monitors environmental and operational conditions around the production area.
* **Node 2 – Warehouse:** Monitors environmental conditions and storage-area parameters.

Both nodes collect sensor data and transmit telemetry to a centralized monitoring platform. The dashboard provides real-time visibility of the factory environment and helps identify abnormal conditions.

---

# 🏗️ System Architecture

```text
                         SMART FACTORY
                              │
              ┌───────────────┴───────────────┐
              │                               │
              ▼                               ▼
       ┌───────────────┐               ┌───────────────┐
       │    NODE 1     │               │    NODE 2     │
       │ Production    │               │   Warehouse   │
       │    Line       │               │               │
       └───────┬───────┘               └───────┬───────┘
               │                               │
               ▼                               ▼
       ┌───────────────┐               ┌───────────────┐
       │ Temperature   │               │ Temperature   │
       │ Humidity      │               │ Humidity      │
       │ Pressure      │               │ Pressure      │
       │ Other Sensors │               │ Other Sensors │
       └───────┬───────┘               └───────┬───────┘
               │                               │
               └───────────────┬───────────────┘
                               │
                               ▼
                    ┌────────────────────┐
                    │ IoT Communication  │
                    │ Ethernet / MQTT    │
                    └─────────┬──────────┘
                              │
                              ▼
                    ┌────────────────────┐
                    │ Monitoring Platform│
                    │    Dashboard       │
                    └─────────┬──────────┘
                              │
                              ▼
                    ┌────────────────────┐
                    │ Real-Time Factory  │
                    │ Data Visualization │
                    └────────────────────┘
```

---

# 🏭 Node 1 – Production Line

**Node 1** is responsible for monitoring the conditions of the factory's **production line**.

The node continuously collects sensor data and sends the information to the central IoT monitoring dashboard.

### Parameters Monitored

* 🌡️ Temperature
* 💧 Humidity
* 📊 Pressure
* ⚙️ Production-area conditions
* 📡 Sensor/device status

### Main Responsibilities

* Real-time sensor data acquisition
* Environmental parameter monitoring
* Data processing using embedded firmware
* Ethernet/IoT communication
* Telemetry transmission
* Production-line status monitoring
* Abnormal-condition detection

---

# 📦 Node 2 – Warehouse

**Node 2** is dedicated to monitoring the **warehouse/storage area**.

Warehouse environmental conditions are important for maintaining suitable storage conditions for materials, components, and products.

### Parameters Monitored

* 🌡️ Temperature
* 💧 Humidity
* 📊 Pressure
* 📦 Warehouse environmental conditions
* 📡 Sensor/device status

### Main Responsibilities

* Continuous environmental monitoring
* Sensor data acquisition
* Real-time telemetry transmission
* Warehouse condition monitoring
* Threshold-based status indication
* Remote visualization through the dashboard

---

# 📊 Real-Time Dashboard

The system includes a centralized dashboard for monitoring both factory nodes.

The dashboard provides separate visualization for:

### Node 1 – Production Line

* Temperature
* Humidity
* Pressure
* Production-line status
* Sensor telemetry
* Device connectivity

### Node 2 – Warehouse

* Temperature
* Humidity
* Pressure
* Warehouse status
* Sensor telemetry
* Device connectivity

The dashboard allows users to compare conditions between the **production line and warehouse** from a single monitoring interface.

---

# 🔄 Data Flow

```text
Sensors
   │
   ▼
Arduino / Embedded Controller
   │
   ▼
Sensor Data Acquisition
   │
   ▼
Data Processing
   │
   ▼
Ethernet Communication
   │
   ▼
IoT / MQTT Telemetry
   │
   ▼
Cloud Monitoring Platform
   │
   ▼
Real-Time Dashboard
```

---

# ⚙️ Node Communication

Each node operates as an independent monitoring unit.

```text
NODE 1
Production Line
     │
     ├── Sensors
     ├── Data Processing
     └── Ethernet / IoT
             │
             ▼
        Central Dashboard
             ▲
             │
     Ethernet / IoT
     ┌───────┴───────┐
     │               │
NODE 2          Warehouse
     │
     ├── Sensors
     ├── Data Processing
     └── Telemetry
```

This architecture makes the system **modular and scalable**, allowing additional monitoring nodes to be added in the future.

---

# 🛠️ Hardware Used

### Main Controller

* Arduino-based embedded controller

### Communication

* Ethernet Shield
* Ethernet network

### Sensors

* **DHT11** – Temperature and Humidity
* **Pressure Sensor**
* Additional sensors for factory monitoring

### Other Components

* Connecting wires
* Power supply
* Sensor modules
* Network infrastructure

---

# 💻 Software & Technologies

### Programming

* **C / C++**
* Arduino programming

### Development Environment

* **Arduino IDE**

### Communication

* **Ethernet**
* **MQTT / IoT Telemetry**

### Dashboard

* Real-time IoT monitoring dashboard
* Telemetry visualization
* Node-wise monitoring

### Core Concepts

* IoT
* Embedded Systems
* Sensor Interfacing
* Data Acquisition
* Real-Time Monitoring
* Industrial Automation
* Networking
* Remote Monitoring
* Cloud Telemetry

---

# 🔧 Key Features

* ✅ Two-node industrial monitoring architecture
* ✅ Production Line monitoring
* ✅ Warehouse monitoring
* ✅ Real-time temperature monitoring
* ✅ Humidity monitoring
* ✅ Pressure monitoring
* ✅ Sensor data acquisition
* ✅ Ethernet-based communication
* ✅ IoT telemetry
* ✅ Real-time dashboard
* ✅ Node-wise data visualization
* ✅ Threshold-based monitoring
* ✅ Device connectivity monitoring
* ✅ Modular and scalable architecture

---

# 🚧 Challenges Faced

During development and integration, several practical challenges were addressed.

### 1. Sensor Noise

Sensor readings were sometimes unstable or fluctuated due to environmental conditions and hardware noise.

**Approach:** Sensor validation, calibration, and software-based filtering were used to improve data reliability.

### 2. Ethernet Connectivity

Maintaining reliable communication between the embedded node and monitoring platform required troubleshooting network configuration and communication issues.

### 3. Real-Time Data Transmission

The system needed to collect sensor readings and transmit telemetry without significantly affecting the monitoring cycle.

### 4. Multiple Node Management

Managing telemetry from two independent nodes required proper identification and organization of **Production Line** and **Warehouse** data.

### 5. Dashboard Visualization

Organizing multiple parameters and nodes on a single dashboard required clear telemetry mapping and widget configuration.

### 6. Sensor Integration

Different sensors required different interfacing and data-processing approaches.

---

# 📈 Scalability

The system is designed with a modular architecture, allowing additional nodes to be integrated into the factory network.

Future nodes could include:

```text
Node 1 → Production Line
Node 2 → Warehouse
Node 3 → Quality Control
Node 4 → Packaging Area
Node 5 → Power Monitoring
Node 6 → Machine Monitoring
```

Each node can collect its own sensor data and transmit telemetry to the same centralized monitoring platform.

---

# 🚀 Future Enhancements

The project can be extended with:

* Machine condition monitoring
* Predictive maintenance
* Energy consumption monitoring
* Machine vibration monitoring
* Gas/leak detection
* Fire and smoke detection
* Automated alerts
* Email/SMS notifications
* Mobile application
* AI-based anomaly detection
* Historical data analytics
* Production efficiency monitoring
* Industrial gateway integration
* Additional IoT nodes

---

# 🎯 Applications

The system can be adapted for:

* Smart Manufacturing
* Industrial IoT
* Factory Automation
* Production Line Monitoring
* Warehouse Monitoring
* Environmental Monitoring
* Machine Monitoring
* Remote Industrial Monitoring
* Smart Industry Applications

---

# 📚 Learning Outcomes

This project provided practical experience in:

* **Embedded C/C++ programming**
* Arduino development
* Sensor interfacing
* Temperature and humidity monitoring
* Pressure sensing
* Data acquisition
* Ethernet networking
* IoT architecture
* MQTT telemetry
* Real-time dashboard development
* Industrial monitoring
* Hardware debugging
* Network troubleshooting
* Multi-node IoT system design

---

# 📁 Suggested Repository Structure

```text
Smart_Factory_Monitoring_System/
│
├── Node1_ProductionLine/
│   ├── Node1_ProductionLine.ino
│   └── README.md
│
├── Node2_Warehouse/
│   ├── Node2_Warehouse.ino
│   └── README.md
│
├── Dashboard/
│   └── Dashboard_Configuration
│
├── Documentation/
│   ├── System_Architecture
│   └── Circuit_Diagram
│
└── README.md
```

---

# 🎯 Project Outcome

The **Smart Factory Monitoring System** demonstrates a practical **Industrial IoT architecture** using two independent monitoring nodes for a production line and warehouse.

The system successfully combines **embedded programming, sensor interfacing, Ethernet communication, IoT telemetry, real-time data acquisition, and dashboard visualization** to provide centralized monitoring of factory conditions.

The modular two-node architecture also provides a foundation for expanding the system into a larger **Smart Manufacturing / Industry 4.0 monitoring platform**.

---

## 👨‍💻 Project Information

**Project:** Smart Factory Monitoring System
**Node 1:** Production Line
**Node 2:** Warehouse
**Programming:** C / C++
**Platform:** Arduino
**Communication:** Ethernet / IoT
**Sensors:** DHT11, Pressure Sensor, Additional Sensors
**Application:** Industrial IoT / Smart Manufacturing
