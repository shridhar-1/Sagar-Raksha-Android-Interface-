# 🌊 Sagar Raksha - Android Interface

![GSSoC 2026](https://img.shields.io/badge/GSSoC-2026-orange)
![Kotlin](https://img.shields.io/badge/Kotlin-Native-blue)
![Open Source](https://img.shields.io/badge/Open%20Source-Welcome-brightgreen)

## 📖 About The Project
**Sagar Raksha** is a comprehensive marine safety and communication system designed to protect fishermen at sea. Deep-water environments often lack reliable cellular network coverage, making emergency communication difficult. 

To solve this, Sagar Raksha utilizes a custom hardware network powered by **bare-metal ATmega328P microcontrollers** and **LoRa (Long Range) technology** to establish low-power, long-range telemetry. 

**This repository contains the Kotlin-based Android application** that serves as the user interface for the system. The app interfaces with the hardware network to display real-time telemetry, broadcast SOS alerts, and track location data when standard networks fail.

## ✨ Key Features (Planned)
* **Real-Time Telemetry Dashboard:** Displaying incoming data from the LoRa hardware nodes.
* **Emergency SOS Broadcasting:** A one-touch trigger to send distress signals across the localized mesh network.
* **Offline Location Tracking:** Mapping coordinates received via the hardware modules without needing an active internet connection.
* **Hardware Connectivity:** Seamless Bluetooth/Serial bridging between the Android device and the primary ATmega328P receiver node.

## 🛠️ Tech Stack
* **Language:** Kotlin
* **Framework:** Android SDK
* **Hardware Ecosystem:** ATmega328P (Bare-metal C/C++), LoRa Modules

## 🚀 Getting Started
To get a local copy up and running, follow these simple steps:

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git](https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git)
