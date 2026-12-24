# Autonomous IoT Asset Tracker with Two-Way Pull Telemetry

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![Platform](https://img.shields.io/badge/platform-ESP32-blue)
![Backend](https://img.shields.io/badge/backend-Node.js-green)
![License](https://img.shields.io/badge/license-MIT-blue)

## 📌 Project Overview
This project is an enterprise-grade, resilient IoT asset tracking system developed as a Major Project for the MCA program at Amity University, Jharkhand. It features a hybrid hardware-software architecture that bridges an ESP32 microcontroller with a custom Node.js middleware server to deliver real-time, zero-cost GPS telemetry.

Initially architected for direct GNSS-Cellular positioning via a SIM A7670C module, the project underwent an agile pivot due to a severe hardware voltage clash. The transport layer was abstracted to utilize the ESP32's native 802.11 Wi-Fi, routing data through a local API gateway exposed via Ngrok. This approach bypassed the heavy computational overhead of embedded SSL/HTTPS handshakes required by modern APIs.

## 🚀 Key Features
* **Two-Way Pull Telemetry:** The ESP32 acts as an asynchronous polling client. It sits quietly until interrogated via a WhatsApp command, conserving API calls and preventing spam bans.
* **Middleware API Gateway:** A custom Node.js (`Express.js`) server handles heavy HTTPS handshakes with external services, allowing the ESP32 to send lightweight, unencrypted HTTP GET requests.
* **Multi-Channel Alerting:** Automated payload dispatch via Twilio (WhatsApp) and Nodemailer (Gmail SMTP).
* **Live WebSockets Dashboard:** A real-time `Socket.io` and `Leaflet.js` web interface for live dot-on-map tracking without page refreshes.
* **"Zero-Signal" Fallback:** Intelligent error handling that detects indoor satellite blind spots and formats specialized alerts instead of broken coordinate links.

## 🧰 Hardware Architecture
* **Microcontroller:** ESP32 Development Board (Dual-core, native Wi-Fi).
* **GNSS Module:** BN-220 GPS/GLONASS. Chosen for its compact form factor, lack of failure-prone EEPROM batteries, and rapid Time-To-First-Fix (TTFF).

### Circuit Schematic
```text
       +---------------------------------------+
       |           ESP32 Dev Board             |
       |                                       |
       |  [USB PORT] <---- (To Power/Laptop)   |
       |                                       |
       |  (VIN) 5V [o]--------------------[VCC] (RED)
       |                                       |
       |  (GND)    [o]--------------------[GND] (BLACK)
       |                                       |   BN-220 GPS
       |  (GPIO 18)[o]<-------------------[TX]  (WHITE)
       |                                       |
       |  (GPIO 19)[o]------------------->[RX]  (GREEN)
       |                                       |
       +---------------------------------------+

       ## Hardware Prototype

|                                   |
+-----------------------------------+
```

## Hardware Prototype

<p align="center">
  <img src="https://github.com/user-attachments/assets/9d30575c-f77b-4427-9bf5-83c0681ce120" alt="ESP32 Cellular IoT Tracker - View 1" width="320" />
  &nbsp;&nbsp;
  <img src="https://github.com/user-attachments/assets/78191d12-9a56-4cd9-b810-356d9fd46e93" alt="ESP32 Cellular IoT Tracker - View 2" width="320" />
</p>

<p align="center">
  <em>ESP32 + SIMCom A7670C LTE cellular modem + BN-220 GNSS receiver prototype</em>
</p>
## Bill of Materials (BOM)

| Component | Model / Specification | Qty | Role in Architecture |
| :--- | :--- | :---: | :--- |
| **Microcontroller** | ESP32 Development Board (Dual-Core, Wi-Fi/BLE) | 1 | Core MCU handling UART parsing, HTTP GET telemetry, and fallback logic |
| **Cellular Modem** | SIMCom A7670C 4G LTE Module + SMA Antenna | 1 | Cellular data uplink for continuous field telemetry independent of Wi-Fi |
| **GNSS Receiver** | Beitian BN-220 GPS/GLONASS Module | 1 | Real-time NMEA coordinate acquisition with fast Time-To-First-Fix (TTFF) |
| **Prototyping Boards** | 400-Point Solderless Breadboards | 2 | Modular circuit assembly and power rail distribution |
| **Interconnects** | Male-to-Male / Male-to-Female Jumper Wires | 1 set | UART (`TX`/`RX`) and `5V`/`GND` bus connections |
| **Power & Programming** | Micro-USB / USB-C Cable + Battery Holder | 1 | Firmware flashing, serial debugging, and portable field power |
| **Test & Diagnostics** | UNI-T UT890D+ True RMS Digital Multimeter | 1 | Rail voltage verification, continuity checks, and current draw testing |
