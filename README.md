# curated-mobile-app-IOT
curated-mobile-app-IOT

# 100 Curated IoT + AI + Offline-First Mobile App Ideas
### Powered by Arduino · ESP32 · Raspberry Pi

> Every project on this list combines a **mobile app (Android/iOS)** with embedded hardware.
> All apps are **offline-first** — they work without internet using local Wi-Fi, Bluetooth, BLE, or USB Serial.
> Hardware suggestions are listed per project. AI runs either **on-device (phone)** or **on the edge (Raspberry Pi)**.

---

## Legend

| Symbol | Meaning |
|--------|---------|
| 🟢 Arduino | Best suited for Arduino Uno/Nano/Mega |
| 🔵 ESP32 | Best suited for ESP32 / ESP8266 |
| 🔴 RPi | Best suited for Raspberry Pi (any model) |
| 🔵🔴 | ESP32 + Raspberry Pi combo |
| 🟢🔵 | Arduino + ESP32 combo |
| 📱 Android | Android app preferred |
| 🍎 iOS | iOS app preferred |
| 📱🍎 | Both platforms |
| 🤖 AI | Includes on-device or edge AI/ML |
| 📴 Offline | 100% offline capable |

---

## Table of Contents
1. [Home Automation & Smart Environment (1–15)](#1-home-automation--smart-environment)
2. [Agriculture & Plant Care (16–25)](#2-agriculture--plant-care)
3. [Health & Wearables (26–35)](#3-health--wearables)
4. [Security & Safety (36–45)](#4-security--safety)
5. [Industrial & Workshop (46–55)](#5-industrial--workshop)
6. [Environmental Monitoring (56–65)](#6-environmental-monitoring)
7. [Robotics & Automation (66–75)](#7-robotics--automation)
8. [Energy & Utilities (76–82)](#8-energy--utilities)
9. [Education & STEM Labs (83–90)](#9-education--stem-labs)
10. [Specialty & Creative (91–100)](#10-specialty--creative)

---

## 1. Home Automation & Smart Environment

---

### 1. SmartRoom Dashboard
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
A central room controller app that connects over local Wi-Fi to an ESP32 hub. The hub collects data from DHT22 (temperature/humidity), BMP280 (barometric pressure), PIR motion sensor, and a light-dependent resistor (LDR). The mobile app displays all sensor readings on a live dashboard, controls relay-switched lights and a fan, and shows historical graphs stored in onboard SPIFFS flash memory.

**AI Component:**
On-device ML model predicts optimal room temperature setpoint based on time-of-day, occupancy patterns, and weather trends learned over 2 weeks of use.

**Tech Stack:**
- ESP32 with Arduino framework (ESPAsyncWebServer)
- MQTT broker running on ESP32 (mosquitto port)
- Flutter app with `mqtt_client` package
- SQLite local storage on the phone
- TensorFlow Lite micro-model for comfort prediction

**Key Features:**
- Auto-adjust fan speed via PWM based on predicted comfort
- Offline scheduling with RTC module (DS3231)
- One-tap scene control: Movie Mode, Sleep Mode, Work Mode
- Exports weekly CSV reports over local Wi-Fi

---

### 2. AirQuality Guardian
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Monitors indoor air quality using an MQ-135 (CO2/VOC), MQ-7 (carbon monoxide), DHT22, and a GP2Y1010AU0F dust sensor. The ESP32 processes readings and serves data to the phone app over BLE (Bluetooth Low Energy). The app shows color-coded air quality index (AQI), historical trends per pollutant, and sends phone vibration alerts when CO or VOC spikes occur — no internet needed.

**AI Component:**
Anomaly detection model running on the phone flags unusual VOC spikes correlated with time-of-day (e.g., cooking hours vs. chemical exposure events) and classifies the likely source.

**Tech Stack:**
- ESP32 BLE server (NimBLE library)
- React Native app with BLE Manager
- Hive local database for trend storage
- PyTorch Mobile anomaly classifier (200KB model)

**Key Features:**
- AQI calculated per WHO 2021 standards
- Push vibration alert when CO exceeds 35 ppm
- Multi-room mode: pair up to 4 ESP32 nodes simultaneously
- Color-breathing LED ring (WS2812B) on device reflects AQI visually

---

### 3. SmartLock BLE
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
A DIY BLE-controlled door lock using an ESP32, a 12V solenoid lock, a relay module, and an OLED display. The mobile app stores encrypted digital keys locally and authenticates to the ESP32 via AES-128 BLE challenge-response — no cloud, no Wi-Fi required. Supports multiple users, time-limited guest keys, and logs every entry to SPIFFS on the ESP32.

**Tech Stack:**
- ESP32 BLE with custom GATT service
- AES-128 challenge-response authentication
- Flutter app with local SQLite key store
- OLED SSD1306 status display

**Key Features:**
- Offline key generation — works in basements, garages, remote cabins
- Guest key time-window: grant access for 2 hours, auto-expires
- Door ajar detection with buzzer alert after 30 seconds
- Full entry/exit log viewable in the app, downloadable as CSV

---

### 4. AutoBlind Controller
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
Controls motorized window blinds using a stepper motor (28BYJ-48 + ULN2003 driver) driven by Arduino, with an ESP32 handling Wi-Fi communication to the app. The app sets schedules, sunrise/sunset times (calculated offline using a lat/lon solar algorithm), and manual position control. An LDR sensor auto-adjusts blinds based on light intensity thresholds.

**Tech Stack:**
- Arduino Nano for stepper motor control
- ESP32 as Wi-Fi bridge with local HTTP server
- Kotlin Android app
- Sunrise/sunset calculated via NOAA solar algorithm (no API needed)

**Key Features:**
- Offline solar schedule: blinds open at sunrise, partially close at noon glare
- Physical manual override button on the device
- Multiple blind groups: bedroom, living room, office
- Calibration routine stores fully-open and fully-closed step counts in EEPROM

---

### 5. Smart Irrigation Timer
**Hardware:** 🔵 ESP32 | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Controls up to 8 garden irrigation zones via relay modules driven by an ESP32. A capacitive soil moisture sensor (STEMMA) per zone measures actual soil wetness. The app shows moisture levels per zone, sets watering schedules, and overrides any zone manually over local Wi-Fi. An RTC (DS3231) ensures accurate scheduling even without internet.

**Tech Stack:**
- ESP32 with ESPAsyncWebServer REST API
- 8-channel relay module
- Capacitive soil moisture sensors (STEMMA)
- Android app (Jetpack Compose) connecting over LAN
- Local SQLite schedule storage

**Key Features:**
- Rain-skip logic: reads rain sensor and skips scheduled watering automatically
- Flow meter integration: measures actual water volume used per zone
- Monthly water usage report exportable from the app
- Offline-first: all logic runs on ESP32; app just controls and monitors

---

### 6. Leak Sentinel
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
A network of water leak detection nodes placed under sinks, near water heaters, and in basements. Each node uses a WT901C capacitive water sensor and a buzzer. All nodes communicate via ESP-NOW (peer-to-peer ESP32 protocol — no router needed). A central ESP32 hub collects alerts and broadcasts them via BLE to the mobile app, which logs every alert with timestamp and node location.

**Tech Stack:**
- Multiple ESP32 nodes using ESP-NOW mesh
- Central hub ESP32 with BLE server
- Flutter app as BLE client
- SPIFFS log storage on hub

**Key Features:**
- ESP-NOW works without a Wi-Fi router — true offline mesh
- Battery-powered nodes with deep sleep (2-year battery life on 18650)
- App maps show which node triggered and when
- Alert history retained for 90 days on hub flash memory

---

### 7. Noise Level Monitor
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Uses a MAX4466 electret microphone amplifier connected to ESP32 ADC to continuously measure sound pressure levels in dB. The app shows real-time dB meter, 24-hour trend graphs, and color-coded noise risk zones. Data is logged locally on the ESP32's SD card module.

**AI Component:**
On-device audio classifier trained on 5 sound categories: speech, music, machinery, traffic, and silence. Classifies the noise source and logs the category alongside the dB level — useful for understanding what's making your home noisy.

**Tech Stack:**
- ESP32 with I2S microphone (INMP441)
- BLE audio data streaming (averaged dB values, not raw audio)
- TensorFlow Lite sound classifier on phone
- React Native app

**Key Features:**
- WHO noise exposure limits shown as daily accumulated dose
- Detects sudden loud events (dog bark, door slam) and logs spikes
- Sleep hours protection mode: silent phone vibration on exceeded thresholds
- Hourly CSV log downloadable from ESP32 web server

---

### 8. Baby Room Environment Monitor
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Monitors a baby's sleeping environment using BME280 (temp/humidity/pressure), MQ-135 (CO2 proxy), a sound sensor, and an MLX90614 IR thermometer (non-contact temperature). The ESP32 serves all data over local Wi-Fi to the parent's phone. The app shows a baby-room safety score and sends silent phone alerts when any parameter goes out of safe range.

**AI Component:**
ML model predicts whether current environmental conditions match the baby's usual crying patterns, helping parents anticipate discomfort before it escalates.

**Tech Stack:**
- ESP32 with local HTTP/WebSocket server
- Flutter app
- TFLite classification model trained on public infant cry datasets
- Local data stored in SPIFFS

**Key Features:**
- Safe range presets based on AAP (American Academy of Pediatrics) guidelines
- Quiet alert mode: phone vibrates instead of sound notifications at night
- Temperature trend charts: overnight temperature stability visualization
- No cloud: all data stays in your home network

---

### 9. Multi-Zone Thermostat
**Hardware:** 🔴 RPi | **App:** 📱🍎 | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
A DIY smart multi-zone thermostat using a Raspberry Pi as the central controller with DS18B20 digital temperature sensors in each room connected via 1-Wire bus. Controls zone heating valves or fan coil units via relay HAT. The mobile app shows per-room temperature, sets zone setpoints, and displays heating schedules — all on the local network.

**AI Component:**
Raspberry Pi runs a Python-based heating prediction model (scikit-learn) that learns how long each zone takes to reach target temperature and pre-heats rooms accordingly, improving energy efficiency.

**Tech Stack:**
- Raspberry Pi 3/4 with Python (Flask REST API)
- DS18B20 sensors on 1-Wire bus
- 8-channel relay HAT
- Flutter app over LAN API
- scikit-learn thermal model trained locally

**Key Features:**
- Geo-presence detection: phone Bluetooth proximity triggers home/away mode
- Weekly schedule editor with drag-and-drop time blocks
- Heating degree-day logging for efficiency tracking
- Fully offline: no cloud subscription, no monthly fee

---

### 10. Smart Aquarium Controller
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
Automates and monitors a home aquarium using Arduino for sensor/actuator control (pH probe, DS18B20 temp sensor, TDS meter, relay-controlled heater, lights, and auto-feeder) with ESP32 as the Wi-Fi interface to the mobile app. The app tracks all parameters over time, controls feeding schedules, and sends vibration alerts for out-of-range water chemistry.

**Tech Stack:**
- Arduino Mega (more analog pins) for sensors
- ESP32 as serial-to-Wi-Fi bridge
- Analog pH probe with BNC amplifier board
- Kotlin Android app
- InfluxDB Lite local time-series storage on app

**Key Features:**
- pH and temperature trend graphs over 30-day rolling window
- Auto-feeder servo control: schedule by meal and portion size
- Medication dosing reminder with log
- Water change reminder based on nitrate accumulation proxy model

---

### 11. Garage Door Sentinel
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
Adds smart monitoring to any existing garage door opener using an ESP32, a magnetic reed switch (open/closed state), an HC-SR04 ultrasonic sensor (car present/absent), and a relay to trigger the door opener. The app shows door state, car presence, and logs every open/close event with timestamp. Optional auto-close after 15 minutes if left open.

**Tech Stack:**
- ESP32 with local MQTT broker
- BLE fallback for no-router environments
- React Native app
- SPIFFS event log

**Key Features:**
- Offline BLE mode: works even if home router is down
- Auto-close timer configurable from the app
- Open-door reminder: phone notification after user leaves home proximity (Bluetooth out-of-range)
- Family sharing: multiple phones paired to same ESP32

---

### 12. Staircase Night Light System
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Sequential LED staircase lighting using PIR sensors at top and bottom of stairs connected to Arduino. The Arduino triggers a cascading WS2812B LED strip animation as someone walks up or down, then fades out after a timeout. A Bluetooth HC-05 module allows the phone app to customize animation style, color, brightness, and timeout duration.

**Tech Stack:**
- Arduino Nano
- HC-05 Bluetooth classic module
- WS2812B LED strip (FastLED library)
- Simple Android BLE control app (MIT App Inventor or Kotlin)

**Key Features:**
- Direction-aware animation: ascending vs. descending triggers different color wave directions
- Ambient light sensor: only activates in darkness
- 10 preset animation styles configurable from app
- EEPROM stores settings so device remembers last configuration after power cycle

---

### 13. Window Condensation Alert
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
Measures dew point by pairing indoor temperature (DS18B20) and humidity (DHT22) to calculate the dew point mathematically. If indoor dew point approaches window surface temperature (measured by MLX90614 IR sensor), the app alerts the homeowner to open a window or run ventilation, preventing mold-inducing condensation.

**Tech Stack:**
- Arduino Nano for sensor reading + dew point math
- ESP32 for BLE connectivity
- Flutter app
- Dew point formula: Magnus approximation (no internet needed)

**Key Features:**
- No cloud lookup: all physics calculated on-device
- Green/yellow/red condensation risk display in app
- Historical humidity graph: identify chronically damp periods
- Exportable weekly ventilation report

---

### 14. Smart Dog Door
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
An ESP32-controlled motorized pet door that uses an ESP32-CAM module to identify whether the approaching animal is your pet (authorized) or a stray/pest (deny entry). The servo-actuated door flap only opens on recognized animals. The mobile app shows live camera feed over local Wi-Fi, entry/exit logs, and lets owners define restricted time windows.

**AI Component:**
MobileNetV2 model fine-tuned to distinguish your specific pet(s) from other animals. Model runs on the phone and returns open/deny command back to ESP32 via local HTTP — edge inference at under 200ms.

**Tech Stack:**
- ESP32-CAM (OV2640 camera)
- Servo motor for flap actuation
- Flutter app with local HTTP streaming
- TFLite pet recognition model (transferred from MobileNetV2)

**Key Features:**
- Add new authorized pets by photographing them 20 times in the app
- Night vision mode with IR LEDs
- Daily entry/exit report with thumbnail images
- Pest/stray photo log for wildlife monitoring

---

### 15. Smart Curtain Opener
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
Motorizes existing curtain rails using a stepper motor (NEMA17 + A4988 driver) driven by ESP32. The app controls open/close percentage, sets sunrise/sunset schedules (offline solar calculation), and allows voice-shortcut triggers from the phone. Physical limit switches define full-open and full-closed positions stored in EEPROM.

**Tech Stack:**
- ESP32 + A4988 stepper driver + NEMA17
- Local Wi-Fi REST API
- Ionic/Capacitor cross-platform app
- NOAA solar position algorithm running offline

**Key Features:**
- Curtain position shown as percentage slider in app
- Tilt mode: open to 30% for privacy but allow light
- Double-click physical button for full toggle without phone
- OTA firmware update over local Wi-Fi (no cloud)

---

## 2. Agriculture & Plant Care

---

### 16. GrowBox Autopilot
**Hardware:** 🔴 RPi | **App:** 📱🍎 | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Full automation of an indoor grow box (tent, cabinet, or box). Raspberry Pi controls grow lights (relay), exhaust fan (PWM via L298N), humidifier (relay), and water pump (relay/peristaltic). Sensors include DHT22, capacitive soil moisture array, and a CO2 sensor (MH-Z19B). The phone app shows all parameters on a clean grow dashboard, sets automation rules, and tracks grow-log entries per plant.

**AI Component:**
Pi-hosted decision tree (scikit-learn) trained on VPD (Vapor Pressure Deficit) charts and growth stage data. AI dynamically adjusts temperature and humidity setpoints per growth stage (seedling, vegetative, flowering) for optimal plant transpiration.

**Tech Stack:**
- Raspberry Pi 4 with Python automation scripts
- Flask REST API served on LAN
- MQTT for real-time sensor telemetry
- Flutter app
- SQLite grow journal on phone

**Key Features:**
- VPD-based climate control (more sophisticated than simple temp/humidity targets)
- Photoperiod timer with sunrise/sunset ramp (gradual dimming)
- Grow log with photo diary: timestamped progress photos per plant
- Alert for root rot risk: soil moisture stays high too long

---

### 17. Soil Scout Multi-Sensor
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
A field-deployable stake sensor combining capacitive soil moisture, DS18B20 soil temperature, and a custom EC (electrical conductivity) probe. Multiple stakes communicate via ESP-NOW to a gateway ESP32 that the farmer's phone connects to over BLE. Maps moisture and fertility gradients across a field without any internet or cellular network.

**AI Component:**
KNN model on the phone infers crop water stress index from soil moisture, temperature, and time-since-irrigation, recommending whether to irrigate now, wait, or check for drainage issues.

**Tech Stack:**
- Arduino Pro Mini per stake node (low power)
- ESP32 as ESP-NOW-to-BLE gateway
- React Native app
- TFLite stress index classifier

**Key Features:**
- Mesh-networked stakes up to 500m range (ESP-NOW)
- Sensor node runs 3+ months on 3x AA batteries with deep sleep
- Field map with color gradient overlay showing moisture distribution
- Export field data as CSV for agronomist review

---

### 18. HydroBalancer
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
Manages a hydroponic nutrient reservoir with automated pH and EC dosing. Analog pH probe and EC probe readings are processed by ESP32 to control 4 peristaltic pump relays (pH Up, pH Down, Nutrient A, Nutrient B). The app shows live pH/EC readings, trend graphs, and allows setting target ranges per crop type.

**Tech Stack:**
- ESP32 with analog sensor amplifiers (LM358 op-amp)
- 4 peristaltic dosing pumps
- Local Wi-Fi WebSocket server
- Kotlin Android app
- Atlas Scientific probe libraries (offline)

**Key Features:**
- PID controller on ESP32 for smooth pH correction (avoids overshooting)
- Recipe library: stored nutrient schedules per crop (lettuce, tomatoes, herbs)
- Daily dosing log: volume dispensed per pump per day
- Safety interlock: stops dosing if pH is already far out of range (avoids double-dosing)

---

### 19. TreeHealth Wristband
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
A dendrometer-style sensor band that wraps around a tree trunk to measure micro-changes in circumference (growth/shrinkage) using a precision linear potentiometer. An Arduino Nano logs readings every 30 minutes to an SD card and transmits via HC-05 Bluetooth to the phone app when in range. Circumference changes reveal daily hydration cycles and long-term growth rate.

**AI Component:**
Linear regression model on the phone estimates seasonal growth rate and flags anomalous shrinkage patterns (stress indicators from drought, disease, or root damage).

**Tech Stack:**
- Arduino Nano + 10K linear potentiometer + SD card module
- HC-05 Bluetooth
- Native Android app
- Python-trained model converted to TFLite

**Key Features:**
- Sub-millimeter circumference resolution
- Graphs daily expansion/contraction cycles (trees expand at night)
- Multi-tree monitoring: log data from multiple SD cards in the app
- Annual growth ring rate estimation from circumference delta

---

### 20. FrostFighter Alert
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
Deploys multiple ESP32 frost sensor nodes (DS18B20 + soil moisture) across orchards or market gardens. Nodes communicate via ESP-NOW mesh without Wi-Fi. When any node detects temperature approaching 0°C, the gateway sends a BLE alert to the farmer's phone, which triggers a relay-controlled frost protection system (fans, heaters, sprinklers).

**Tech Stack:**
- Multiple ESP32 nodes with ESP-NOW
- Gateway ESP32 with BLE
- Flutter app
- Offline temperature alarm logic in firmware

**Key Features:**
- 15-minute look-ahead frost prediction using rate-of-temperature-fall algorithm
- SMS-free: all alerts stay local via BLE vibration
- Relay actuation directly from the app for frost protection systems
- Solar-charged 18650 nodes for remote placement

---

### 21. GreenhouseVent AI
**Hardware:** 🔴 RPi | **App:** 📱🍎 | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Automated greenhouse ventilation controller on Raspberry Pi. Reads inside/outside temperature differential, humidity, solar radiation (TSL2591 lux sensor), and CO2 (MH-Z19B). Controls roof vent actuators and circulation fans via relay board. The mobile app shows real-time climate data and a 12-hour historical chart of every controlled variable.

**AI Component:**
LSTM model trained on 6 months of local climate data predicts when to pre-open vents before overheating occurs, rather than reacting after temperature spikes — improving crop quality by 15–20% in trials.

**Tech Stack:**
- Raspberry Pi 3B+ with Python 3
- GPIO relay HAT for vent actuators
- Local Flask API + WebSocket
- TensorFlow Lite LSTM on RPi
- React Native app

**Key Features:**
- Predictive vent opening (not just reactive)
- Wind speed sensor integration: auto-closes vents in high wind
- CO2 enrichment dosing control for photosynthesis optimization
- Grow stage profiles stored per crop type

---

### 22. Beehive Health Sentinel
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Monitors beehive health through internal weight (HX711 load cell), temperature (DS18B20 inside hive), humidity (DHT22), and vibration/sound (piezo microphone). Arduino collects sensor data; ESP32 handles BLE transmission to the beekeeper's app. The app tracks colony weight trends (honey production and swarm loss events become visible as weight changes).

**AI Component:**
Audio FFT analysis on the phone detects pre-swarming behavior from distinctive buzzing frequency shifts (swarming hives produce 1.5–2x higher vibration frequency in the 200–500Hz range 48 hours before swarming).

**Tech Stack:**
- Arduino Nano + HX711 + DS18B20 + DHT22
- ESP32 BLE transmission
- Android app with audio FFT (TarsosDSP library)
- SQLite hive log

**Key Features:**
- Swarm prediction alert 24–48 hours ahead
- Winter cluster monitoring: temperature clustering alerts for colony health
- Honey harvest weight tracking
- Multi-hive support: up to 8 hives per app

---

### 23. VermiCompost Monitor
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Monitors a vermicomposting bin (worm composting system) using temperature, moisture, and a gas sensor (MQ-4 for methane) to ensure optimal worm health conditions. Arduino logs data to SD card; HC-05 Bluetooth syncs to the phone app when the user checks their bin. App gives a bin health score and indicates whether to add water, bedding, or food.

**Tech Stack:**
- Arduino Uno + DHT22 + capacitive moisture + MQ-4 + SD card
- HC-05 Bluetooth
- Simple Kotlin Android app

**Key Features:**
- Bin health score: Green/Yellow/Red based on moisture, temp, gas
- Feeding log: track what you fed and when, with pH trends
- Harvest readiness prediction: estimates days until castings are ready
- Temperature alerts: protects worms from overheating or cold shock

---

### 24. SmartSeed Germination Station
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
Controls a seed germination chamber with precise temperature (PID-controlled heating mat via relay), humidity (humidifier relay), and light (LED timing relay). Multiple DS18B20 probes monitor temperature variance across the germination tray. The app shows per-tray conditions, germination rate logs (manually entered), and calculates Growing Degree Days (GDD) per seed batch.

**Tech Stack:**
- ESP32 with PID library for temperature control
- DS18B20 array on 1-Wire bus
- Local Wi-Fi HTTP server
- Flutter app

**Key Features:**
- Species-specific germination profiles: optimal temp/humidity per plant species
- GDD calculator: estimates days to germination from current temps
- Humidity gradient mapping across the tray
- Photo log per batch: document germination progress

---

### 25. AquaponicsMaster
**Hardware:** 🔴 RPi | **App:** 📱🍎 | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Complete aquaponics system controller managing fish tank and grow bed ecology. Raspberry Pi monitors dissolved oxygen (Atlas Scientific DO probe), pH (Atlas Scientific pH), temperature (DS18B20), water level (ultrasonic), and ammonia (electrochemical sensor). Controls air pump, water pump, and grow light via relay HAT.

**AI Component:**
Nitrogen cycle model: RPi runs a Python simulation of the fish-bacteria-plant nitrogen cycle, predicting ammonia/nitrite spikes 48 hours in advance based on feeding amounts and fish biomass estimates.

**Tech Stack:**
- Raspberry Pi 4
- Atlas Scientific I2C sensor probes
- 8-relay HAT
- Flask API on LAN
- NumPy nitrogen cycle model
- Flutter app

**Key Features:**
- Fish biomass calculator: tracks feeding and estimates growth
- Nitrogen cycle health score per day
- Automatic air pump boost when dissolved oxygen drops
- Fish feeding log with portion size tracking

---

## 3. Health & Wearables

---

### 26. HeartRate BLE Wristband
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱🍎 | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
A DIY wrist-worn heart rate monitor using a MAX30102 pulse oximeter sensor on an Arduino Pro Mini (3.3V, low power) with an ESP32 transmitting data via BLE to the phone. The app shows real-time heart rate, SpO2 (blood oxygen), and HRV (heart rate variability) metrics on a live graph.

**AI Component:**
HRV analysis model detects signs of autonomic nervous system stress by analyzing RMSSD (root mean square of successive differences) and compares against the user's personal baseline, flagging high-stress periods.

**Tech Stack:**
- Arduino Pro Mini 3.3V + MAX30102
- ESP32 BLE server (NimBLE)
- React Native app with D3.js graphing
- TFLite stress detection model

**Key Features:**
- Real-time SpO2 monitoring with alert if below 94%
- 7-day HRV trend graph
- Morning readiness score based on overnight HRV
- 3-month offline data storage on phone

---

### 27. Posture Coach Wearable
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱🍎 | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
A clip-on posture monitor worn on the upper back. An MPU-6050 IMU (accelerometer + gyroscope) detects forward head posture and thoracic rounding. Arduino processes tilt angles; ESP32 transmits via BLE. The phone app shows posture quality score, daily sitting timeline, and the wearable buzzes when poor posture is detected for more than 30 seconds.

**AI Component:**
Gesture recognition model classifies posture states: good upright, slouched, forward head, and lateral lean using 6-axis IMU data with a lightweight CNN trained on posture datasets.

**Tech Stack:**
- Arduino Nano + MPU-6050 + small vibration motor
- ESP32 BLE (acts as relay for Arduino data)
- Flutter app
- TFLite posture classifier (100KB model)

**Key Features:**
- Personalized calibration: user calibrates "perfect posture" on first use
- Hourly posture report: % time in good/poor posture per hour
- Gradual vibration escalation: gentle buzz → stronger buzz if not corrected
- Daily goal streaks: gamified posture improvement

---

### 28. ECG Patch Monitor
**Hardware:** 🟢 Arduino | **App:** 📱🍎 | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
A single-lead ECG monitor using AD8232 ECG front-end sensor with dry electrodes. Arduino Nano reads the analog ECG signal at 500 Hz, transmits raw signal to the phone app over HC-05 Bluetooth. The app renders the ECG waveform in real time and stores 30-second rhythm strips locally.

**AI Component:**
On-phone arrhythmia classifier (derived from PhysioNet open-source ECG datasets) detects normal sinus rhythm, atrial fibrillation, bradycardia, and tachycardia from the incoming signal. Not for clinical diagnosis but for personal monitoring and cardiologist sharing.

**Tech Stack:**
- Arduino Nano + AD8232 + HC-05
- React Native ECG renderer
- TFLite arrhythmia classifier (trained on MIT-BIH dataset)
- PDF report generator (offline, stored locally)

**Key Features:**
- Export 12-hour ECG log as PDF for cardiologist review
- QRS peak detection and heart rate calculation from raw waveform
- Lead-off detection: alerts user to reattach electrode
- 30-day rolling storage of rhythm strips on phone

---

### 29. SleepBreath Monitor
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
A non-contact sleep monitor placed on the bedside table. Uses a radar module (LD2410 mmWave) to detect breathing rate and body movement without physical contact. ESP32 processes radar data and transmits sleep stage estimates via BLE to the phone. No camera, no microphone — purely radar-based privacy-respecting sleep monitoring.

**AI Component:**
Sleep stage classification from breathing rate patterns and movement data. Delta waves in breathing (slow, regular) indicate deep sleep; irregular fast movement and variable breathing suggest REM or wake states.

**Tech Stack:**
- ESP32 + HLK-LD2410 mmWave radar module
- BLE data streaming
- Flutter app with sleep stage timeline
- TFLite sleep stage classifier

**Key Features:**
- Completely passive: no need to wear anything
- Breathing rate graph overnight (normal: 12–20 BPM)
- Sleep stage timeline: light/deep/REM/wake visualization
- Apnea event detection: long breathing pauses flagged for physician review

---

### 30. FeverGuard Wearable
**Hardware:** 🟢 Arduino | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
A wrist or armpit wearable temperature monitor using MLX90614 non-contact IR or LM35 analog sensor on Arduino Pro Mini. Continuously monitors body temperature and transmits via BLE to the phone. Designed for continuous monitoring of patients with fever, post-operative care, or athletes in hot conditions.

**Tech Stack:**
- Arduino Pro Mini + MLX90614 + HC-05
- Kotlin Android app
- Local Room database for 24-hour temperature log

**Key Features:**
- Audible and vibration alert when temperature exceeds 38.5°C
- Temperature log chart with fever episode highlighting
- Medication reminder triggered after fever detected
- Caregiver sharing: export 24-hour temperature chart as image

---

### 31. Muscle Tension EMG Sensor
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Uses a MyoWare 2.0 EMG sensor (surface electromyography) connected to Arduino to measure forearm or neck muscle electrical activity. Detects muscle tension patterns and transmits via Bluetooth. The app shows real-time EMG amplitude, identifies fatigue, and guides relaxation exercises when chronic tension is detected.

**AI Component:**
EMG signal classifier distinguishes relaxed, mild tension, moderate tension, and muscle fatigue states using a trained SVM model running on the phone.

**Tech Stack:**
- Arduino Uno + MyoWare 2.0 EMG sensor
- HC-05 Bluetooth
- Android app with real-time signal rendering
- TFLite SVM wrapper for tension classification

**Key Features:**
- Biofeedback relaxation training: visual EMG bar drops as muscles relax
- Tension heatmap: tracks which hours of day muscle tension peaks
- Repetitive strain injury prevention: alerts when sustained forearm tension detected during typing
- Workout fatigue indicator for physiotherapy applications

---

### 32. GlucoSense Companion
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Companion app and bridge device for FreeStyle Libre CGM (continuous glucose monitor) using ESP32 as a Bluetooth relay. Reads raw CGM data from the FreeStyle Libre sensor via NFC (using the PN532 NFC module), processes locally, and sends to the phone app. Eliminates the need for the proprietary reader device.

**AI Component:**
Glucose trend prediction model: forecasts blood glucose 30 minutes ahead using LSTM trained on the user's personal 30-day CGM history. Warns of impending hypoglycemia before symptoms appear.

**Tech Stack:**
- ESP32 + PN532 NFC module
- xDrip+ inspired open-source app framework (Android)
- TFLite LSTM glucose predictor
- SQLite 90-day glucose log

**Key Features:**
- Real-time glucose graph with trend arrow (rising/falling/stable)
- 30-minute ahead glucose forecast
- Hypoglycemia alert at 70 mg/dL with vibration
- Meal impact tracker: log meals and see glucose response per food type

---

### 33. Hydration Reminder Band
**Hardware:** 🟢 Arduino | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
Smart water bottle cap with a load cell (HX711) inside measuring remaining water volume. Arduino tracks how much water is consumed throughout the day. A small BLE module on the bottle transmits consumption data to the phone app. The app shows daily hydration progress and the bottle cap blinks LEDs and vibrates as reminders when intake is behind schedule.

**Tech Stack:**
- Arduino Nano + HX711 load cell + NeoPixel ring
- BLE HM-10 module
- Flutter app
- Offline hydration goal calculation (body weight-based)

**Key Features:**
- Personalized daily goal based on user weight and activity level
- Time-based reminders: calculates expected intake per hour
- Temperature-adjusted goals: higher targets on hot days (manual weather input)
- 7-day hydration compliance chart

---

### 34. Spirometer DIY Lung Tester
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
A simple peak flow / spirometry device using a MPXV7002DP differential pressure sensor connected to a 3D-printed mouthpiece. Arduino measures airflow rate during a forced expiration maneuver. Transmits FEV1 (forced expiratory volume) and PEF (peak expiratory flow) estimates to the phone app for tracking respiratory health.

**AI Component:**
Spirometry effort quality classifier evaluates whether the blow maneuver was performed correctly (acceptable vs. suboptimal effort) based on the flow-time curve shape.

**Tech Stack:**
- Arduino Nano + MPXV7002DP + 3D-printed housing
- Bluetooth HC-05
- Android app with spirometry graph rendering
- ATS/ERS spirometry acceptability criteria coded offline

**Key Features:**
- FEV1, PEF, and FVC estimation (calibrated against known values)
- Personal best tracking over time
- COPD/asthma zone coloring (Green/Yellow/Red) based on % personal best
- Physician-shareable PDF report of 30-day trend

---

### 35. EMS Recovery Analyzer
**Hardware:** 🔵 ESP32 | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Pairs with a DIY electrical muscle stimulation (EMS) recovery device. ESP32 controls stimulation waveform parameters (frequency, pulse width, intensity) via a high-voltage isolated driver circuit. The phone app lets athletes set recovery protocols and logs treatment sessions.

**AI Component:**
AI model recommends EMS protocol (frequency, intensity, duration) based on the user's logged training load, muscle soreness input, and HRV data from a paired heart rate sensor.

**Tech Stack:**
- ESP32 + isolated EMS driver circuit
- BLE control interface
- Android app
- Rule-based AI recommendation engine (no cloud)

**Key Features:**
- Pre-set EMS programs: warm-up, active recovery, passive recovery, strength
- 7-day recovery protocol planner
- Training load input: syncs with offline workout log
- Safety interlock: maximum intensity limits enforced in firmware

---

## 4. Security & Safety

---

### 36. AI Doorbell Camera
**Hardware:** 🔴 RPi | **App:** 📱🍎 | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
A Raspberry Pi-powered video doorbell with a Pi Camera Module v3 and a PIR motion sensor trigger. The Pi runs a YOLOv8 Nano model locally to detect persons vs. animals vs. package deliveries. Streams live video to the phone app over local Wi-Fi. No cloud subscription — all video stored on a local USB drive.

**AI Component:**
On-Pi person detection (YOLOv8 Nano at ~15 FPS on RPi 4) classifies visitor as known face (stored locally), unknown person, or delivery package. Sends BLE/Wi-Fi push to phone app.

**Tech Stack:**
- Raspberry Pi 4 + Pi Camera Module v3
- YOLOv8 Nano (ultralytics, runs on RPi)
- face_recognition library for known visitor identification
- Flask MJPEG stream to phone
- Flutter app

**Key Features:**
- Offline face recognition: add family faces by photographing them 10 times
- Motion-triggered 30-second clip saved locally (not cloud)
- Two-way audio via phone microphone + Pi speaker
- Night vision mode with IR cut filter control

---

### 37. Perimeter Laser Tripwire
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
An invisible infrared beam tripwire security system using IR LED emitter/receiver pairs across doorways or windows. Arduino detects beam break events and triggers a buzzer relay. ESP32 transmits alerts via BLE to the phone and logs each event with timestamp to SPIFFS.

**Tech Stack:**
- Arduino Uno + IR beam pairs + relay buzzer
- ESP32 BLE alert system
- React Native app
- SPIFFS event log

**Key Features:**
- Multi-zone: up to 6 independent beams per Arduino
- Zone naming: "Back door", "Garage entrance", "Storage room"
- Test mode: previews beam alignment with beam-break feedback
- Alert history: timestamps and zone identity for last 200 events

---

### 38. SafeBox Tamper Monitor
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
Installs inside a home safe or cabinet. Reed switch detects door open/close; a tilt sensor detects if the safe is being moved or tilted; a light sensor detects sudden light exposure when door opens. Arduino monitors all sensors; ESP32 sends BLE alert to phone immediately when tamper is detected, with a siren relay trigger option.

**Tech Stack:**
- Arduino Nano + reed switch + tilt sensor + LDR + relay siren
- ESP32 BLE
- Flutter app with event log

**Key Features:**
- Authorized open mode: disable alerts via phone for planned access
- Instant BLE push notification on any tamper event
- Escalation: 3 failed access attempts triggers louder siren
- 90-day tamper event history on phone

---

### 39. WorkerSafety Wearable
**Hardware:** 🔵 ESP32 | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
A clip-on safety wearable for industrial workers using MPU-6050 IMU + MAX30102 (heart rate/SpO2) + MQ-7 (CO gas). ESP32 processes sensor data locally and broadcasts BLE alerts. The phone app shows worker vitals on a supervisor dashboard. Workers in the same area connect peer-to-peer via ESP-NOW — no router needed on the factory floor.

**AI Component:**
Fall detection algorithm using 6-axis IMU data: distinguishes a genuine fall event (sudden deceleration below 0.3g followed by stillness) from normal kneeling or sitting, with <3% false positive rate.

**Tech Stack:**
- ESP32 + MPU-6050 + MAX30102 + MQ-7
- ESP-NOW mesh for multi-worker local comms
- Android supervisor app
- Threshold-based fall detection + SVM classifier

**Key Features:**
- Fall detection with 30-second auto-cancel for conscious workers
- CO level alert below safe exposure limits (25 ppm TWA)
- Low SpO2 alert for confined space entry situations
- Supervisor view: all worker statuses on one dashboard screen

---

### 40. Vehicle Tracker (Offline GPS Log)
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
Covert vehicle tracker using ESP32 + NEO-6M GPS module + SD card. Logs GPS tracks to the SD card continuously. When the vehicle owner's phone comes within BLE range (i.e., when they approach the vehicle), the app automatically downloads the latest GPS tracks and displays the route map offline using OpenStreetMap tiles cached on the phone.

**Tech Stack:**
- ESP32 + NEO-6M GPS + SD card module
- 18650 battery with solar charging option
- BLE file transfer to phone
- Flutter app with offline map tiles (flutter_map + mbtiles)

**Key Features:**
- Auto-download on BLE proximity: no manual sync needed
- Offline map rendering using cached OSM tiles
- Trip history: start/end time, distance, max speed per trip
- Geofence alerts: BLE notification if vehicle moves outside defined area

---

### 41. Smart Smoke + CO Detector Hub
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
Aggregates data from multiple MQ-2 (smoke/LPG) and MQ-7 (CO) sensors around the home. ESP32 processes all readings and sends alerts via BLE and sound an 85dB alarm piezo. Phone app shows live gas levels per zone, alert history, and monthly status reports. All data stays on-device.

**Tech Stack:**
- ESP32 + MQ-2 + MQ-7 + piezo buzzer
- Multi-node ESP-NOW mesh
- Flutter app

**Key Features:**
- Zone-mapped alerts: know which room triggered
- Differentiated alarms: different buzzer patterns for smoke vs. CO
- Self-test routine: remotely trigger sensor test from app
- Offline — never dependent on cloud to save your life

---

### 42. NightVision Security Cam
**Hardware:** 🔴 RPi | **App:** 📱🍎 | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Low-cost night vision security camera using Raspberry Pi Zero 2W + Pi NoIR Camera + IR LED ring. Streams MJPEG video over local Wi-Fi. Pi runs lightweight motion detection (OpenCV frame differencing) and triggers recording only on detected movement. All footage stored on SD card.

**AI Component:**
YOLOv8 Nano person detector running on the Pi generates object-detected snapshot thumbnails alongside raw footage clips, enabling quick visual scanning of event clips in the app.

**Tech Stack:**
- RPi Zero 2W + Pi NoIR Camera v2 + IR LED ring
- OpenCV motion detection (Python)
- YOLOv8 Nano for person classification
- Local MJPEG stream → Flutter app

**Key Features:**
- Motion-triggered recording: saves storage vs. continuous record
- 10-day rolling footage archive on SD card
- Thumbnail grid view: browse detected-person events quickly
- Multiple camera support via RPi Zero daisy-chain

---

### 43. Elderly Fall Detector
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
A pendant wearable with MPU-6050 IMU and ESP32 worn by elderly individuals. Fall detection algorithm processes accelerometer data on-device and sends BLE alert to a nearby phone or hub device. Hub also functions as a local BLE-to-Wi-Fi bridge to alert multiple family phones on the home network simultaneously.

**AI Component:**
Multi-class fall activity recognition: the model distinguishes fall from ADL (activities of daily living) — walking, sitting, bending — achieving >95% accuracy using threshold + SVM approach on 6-axis data.

**Tech Stack:**
- ESP32 + MPU-6050 + buzzer button (manual SOS)
- BLE hub gateway
- Flutter app (family dashboard)
- SVM classifier from UCI HAR dataset training

**Key Features:**
- Manual SOS button on pendant
- 30-second confirmation countdown before alert (allows dismissal for accidental triggers)
- Automatic family notification on home Wi-Fi
- Activity log: steps estimated and active hours per day

---

### 44. KeyFob Proximity Lock
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Desktop or cabinet lock that automatically unlocks when your phone's BLE signal (or a custom BLE keyfob) comes within range and locks when you walk away. Uses Arduino + BLE module + servo actuator for the lock mechanism. Configurable lock/unlock distance threshold.

**Tech Stack:**
- Arduino Nano + HM-10 BLE + servo motor
- Android app with BLE RSSI proximity detection
- Custom BLE keyfob option (nRF52840 Seeed XIAO)

**Key Features:**
- Configurable proximity threshold: adjust lock/unlock distance
- Manual override: physical keypad PIN backup
- Lock/unlock event log
- Multi-device: authorize up to 5 BLE devices

---

### 45. Smart First Aid Cabinet
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
A first aid cabinet with RFID-tagged medical supplies and reed switch door sensor managed by ESP32. Each supply item has an RFID tag; the app maintains an inventory. When the cabinet is opened, RFID scanner checks which items are inside and identifies depleted stock automatically.

**Tech Stack:**
- ESP32 + RC522 RFID reader + reed switch
- BLE to phone app
- Flutter inventory app
- SPIFFS item database

**Key Features:**
- Automatic inventory check on door open
- Low-stock alerts pushed to phone
- Expiry date tracking per item
- First aid guide library built into the app (offline)

---

## 5. Industrial & Workshop

---

### 46. CNC Machine Monitor
**Hardware:** 🔴 RPi | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
A Raspberry Pi co-processor attached to a CNC router or mill that monitors spindle vibration (ADXL345 accelerometer), spindle speed (hall effect sensor), and feed motor current (ACS712 current sensor). The phone app shows real-time machining quality indicators and tool wear estimates.

**AI Component:**
Tool wear prediction model analyzes vibration frequency spectrum changes (FFT) over the spindle lifetime. Detects the characteristic vibration signature of a dulling end mill and predicts remaining tool life in minutes of cut time.

**Tech Stack:**
- RPi 4 + ADXL345 + ACS712 + hall effect sensor
- Python FFT analysis (NumPy/SciPy)
- scikit-learn tool wear classifier
- Flask API → Android app

**Key Features:**
- Real-time vibration spectrum display (waterfall plot)
- Tool wear % estimate per tool ID
- Estimated remaining tool life countdown
- Spindle load current trending for feed rate optimization

---

### 47. 3D Printer Farm Monitor
**Hardware:** 🔴 RPi | **App:** 📱🍎 | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Multi-printer monitoring hub using Raspberry Pi running OctoPrint or Klipper. Phone app shows live progress of up to 8 printers simultaneously with thermal camera failure detection. No internet — all communication on local Wi-Fi.

**AI Component:**
Spaghetti failure detection: computer vision model (Obico/The Spaghetti Detective open source) analyzes camera frames for signs of print failure (spaghetti stringing, layer shifts) and pauses the print automatically.

**Tech Stack:**
- RPi per printer + OctoPrint
- Failure detection model (PyTorch on RPi 4)
- Local MQTT bus between RPi nodes
- Flutter multi-printer dashboard app

**Key Features:**
- Live camera feeds for all printers on one screen
- Pause/cancel print remotely from phone
- Print time estimates and material consumption
- Failure event thumbnail log with auto-pause records

---

### 48. Soldering Station Logger
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Monitors a DIY or commercial soldering station tip temperature using a K-type thermocouple + MAX6675 module connected to Arduino. Tracks temperature profiles during soldering sessions, logs time-at-temperature data, and tracks tip wear over hundreds of hours.

**Tech Stack:**
- Arduino Nano + MAX6675 + K-type thermocouple
- HC-05 Bluetooth
- Android app
- SQLite session log

**Key Features:**
- Real-time temperature graph during soldering
- Tip wear estimator based on hours at high temperature
- Lead-free soldering temperature guide (243°C minimum) built in
- Session report: time spent in each temperature zone

---

### 49. Dust Collector SmartSwitch
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Automatically switches on a dust collector when a woodworking power tool is turned on, using a current sensor (SCT-013) to detect tool startup current. Arduino processes the current threshold; ESP32 controls a relay to power the dust collector. App allows manual override and threshold adjustment per tool profile.

**Tech Stack:**
- Arduino Nano + SCT-013 clamp current sensor
- ESP32 relay control + local Wi-Fi
- Android app (threshold configuration UI)

**Key Features:**
- Per-tool current thresholds: tablesaw, router, sander have different startup amps
- Configurable run-on time: dust collector stays on 5 seconds after tool stops
- Manual override mode from app
- Power-on event log for each tool

---

### 50. Workshop Air Filtration Controller
**Hardware:** 🔵 ESP32 | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Controls a ceiling-mounted air filtration unit in a woodworking or metal shop using a Plantower PMS5003 particulate matter sensor (PM2.5/PM10) and an MQ-135 VOC sensor. ESP32 auto-adjusts fan speed via PWM based on real-time air quality and transmits data to the phone app.

**AI Component:**
Dust event classifier: identifies sawdust burst events vs. background particulates vs. spray finishing events from the PM sensor time series, allowing automatic protocol switching (e.g., maximum filtration during spray finishing).

**Tech Stack:**
- ESP32 + PMS5003 + MQ-135
- PWM-controlled blower motor (MOSFETs)
- BLE data to phone
- Anomaly classifier for dust event detection

**Key Features:**
- Auto fan speed: 3 levels based on PM2.5 thresholds
- 8-hour PM2.5 exposure dose calculator (OSHA standards)
- Filter maintenance hour tracker based on actual usage
- Activity log: automatically identifies what workshop activity is happening

---

### 51. Laser Cutter Fume Monitor
**Hardware:** 🔵 ESP32 | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Monitors fume extraction effectiveness during laser cutting using a combination of MQ-135 (VOC/CO2), PMS5003 (fine particulates), and a TGS2602 (organic solvent sensor). ESP32 processes sensor fusion and sends phone alerts if fume concentrations exceed safe workshop limits.

**Tech Stack:**
- ESP32 + MQ-135 + PMS5003 + TGS2602
- Local Wi-Fi WebSocket
- Android app with color-coded safety dashboard

**Key Features:**
- Material safety profiles: different alert thresholds for acrylic vs. wood vs. leather
- Fume extraction flow rate monitoring (anemometer option)
- Session-level exposure log for occupational health records
- Auto-pause signal: can send relay signal to pause laser on high fume alert

---

### 52. Filament Dryer Monitor
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Monitors a filament drying box temperature and humidity using DHT22 with an Arduino. Controls the drying temperature via a PID-regulated heating element relay. Phone app shows drying progress, current moisture content estimate, and notifies when filament is ready for printing.

**Tech Stack:**
- Arduino Nano + DHT22 + SSR relay (heating element)
- Bluetooth HC-05
- Android app with PID tuning UI

**Key Features:**
- Filament-specific drying profiles: PETG 65°C/4hr, Nylon 80°C/12hr, PLA 45°C/4hr
- Estimated dryness based on humidity decline curve
- Overshoot protection: PID tuning via app
- Dryer ready notification: phone vibration when done

---

### 53. Bench Power Supply Controller
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
A smart bench power supply front panel using Arduino for ADC/DAC voltage and current control, with ESP32 serving a web UI to the phone over local Wi-Fi. The app remotely sets output voltage (0–30V) and current limit (0–5A), displays live V/I readings, and logs power curves during component testing.

**Tech Stack:**
- Arduino Mega + INA219 power monitor + DAC MCP4725
- ESP32 local web server
- Web app (runs in phone browser — no app install needed)
- Local test log storage

**Key Features:**
- Real-time Watt/Volt/Amp display with 1ms update rate
- Power curve logging during device testing
- Preset voltage profiles: 3.3V, 5V, 12V, custom
- CC/CV mode switching with automatic crossover detection

---

### 54. Laser Alignment System
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
A precision laser alignment helper using quadrant photodiode detectors connected to Arduino. Measures how precisely a laser beam is centered on each detector. Used for optical bench alignment, CNC spindle tramming, and lathe axis alignment. Phone app shows alignment error in X/Y with 0.01mm resolution.

**AI Component:**
Vibration compensation algorithm filters out building vibration from the position readings using a Kalman filter, providing stable readings in noisy workshop environments.

**Tech Stack:**
- Arduino Uno + QSD124 quadrant photodiodes + TL071 op-amps
- HC-05 Bluetooth
- Android alignment display app
- Kalman filter in Arduino firmware

**Key Features:**
- Live X/Y crosshair position display
- Alignment procedure guides for lathe, mill, and laser
- Sub-0.01mm position resolution
- Session log: records alignment quality pre/post adjustment

---

### 55. Reflow Oven Controller
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Converts a toaster oven into a professional SMD reflow oven using Arduino, K-type thermocouples (MAX31855), and SSR relays for top/bottom heating elements. The phone app shows the real-time temperature profile overlaid against the target reflow curve and logs every reflow cycle.

**Tech Stack:**
- Arduino Uno + MAX31855 + SSR relays
- HC-05 Bluetooth
- Android app with real-time profile chart
- Lead-free and leaded reflow profiles pre-loaded

**Key Features:**
- IPC/JEDEC-compliant reflow profiles (SAC305, Sn63Pb37)
- Custom profile editor in the app
- Profile deviation log: how closely actual temperature matched target
- Preheat, soak, reflow, and cooling zone visual indicators

---

## 6. Environmental Monitoring

---

### 56. Radiation Monitor (Geiger Counter)
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
A DIY Geiger counter using a SBM-20 or J305 Geiger-Müller tube with Arduino for pulse counting. Calculates CPM (counts per minute) and converts to µSv/h radiation dose. ESP32 transmits data via BLE to the phone app, which shows current radiation level, alerts when abnormal levels are detected, and logs readings with GPS location.

**Tech Stack:**
- Arduino Nano + GMC tube + HV boost circuit (400V)
- ESP32 BLE
- Flutter app with offline map logging
- GPS module (NEO-6M) for location tagging

**Key Features:**
- Real-time CPM and µSv/h display
- Background vs. elevated vs. dangerous zone color coding
- GPS-tagged radiation map stored offline
- Alarm threshold configurable in app (default: 0.5 µSv/h)

---

### 57. River Level Gauge
**Hardware:** 🔵 ESP32 | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
A waterproof river level gauge using an HC-SR04 ultrasonic sensor (waterproofed with JSN-SR04T variant) measuring water surface distance from the bank. ESP32 logs readings every 5 minutes to SD card and transmits current level + trend via LoRa or BLE to the phone app. Sends alert if level rises faster than a configurable threshold.

**Tech Stack:**
- ESP32 + JSN-SR04T waterproof ultrasonic + SD card
- LoRa SX1278 for longer range (optional)
- Solar charged 18650 battery
- Android app

**Key Features:**
- 30-day water level trend chart
- Flash flood early warning: rate-of-rise detection
- Offline data storage for 6 months at 5-min intervals on SD
- IP65 weatherproof enclosure design files included (3D printed)

---

### 58. Urban Heat Island Mapper
**Hardware:** 🔵 ESP32 | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
A bike-mounted sensor pack (ESP32 + BME280 + GPS) that records hyper-local temperature, humidity, and pressure along cycling routes. The phone app collects GPS-tagged readings as the cyclist moves, building a personal urban heat island map of their city stored offline.

**AI Component:**
Spatial interpolation model estimates temperature between measured points on the map, generating smooth heat gradient overlays even with sparse measurements.

**Tech Stack:**
- ESP32 + BME280 + NEO-6M GPS
- BLE data to phone during ride
- Flutter app with offline OSM map
- Kriging interpolation for heat gradient rendering

**Key Features:**
- Real-time temperature overlay on cycling route map
- Compares readings across different rides to build long-term heat maps
- Identifies chronically hot urban spots (pavement type, lack of shade)
- Export as GeoJSON for urban planning research

---

### 59. Wildfire Smoke Particle Monitor
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
Outdoor-mounted ESP32 + PMS7003 (laser particle counter) monitoring PM1.0, PM2.5, and PM10 in real time during wildfire season. A solar panel + 18650 battery provides continuous power. Phone app receives readings via local Wi-Fi and displays AQI with health recommendation overlays for vulnerable users.

**Tech Stack:**
- ESP32 + PMS7003 + solar charging
- Local Wi-Fi REST API
- React Native app
- AQI calculation per EPA standards (offline formula)

**Key Features:**
- AQI by PM2.5 and PM10 calculated offline (no API needed)
- Health category advice: Safe, Moderate, Unhealthy for Sensitive Groups, etc.
- 7-day PM trend chart
- Alert when PM2.5 exceeds 35 µg/m³ (WHO daily guideline)

---

### 60. Ocean Buoy Data Logger
**Hardware:** 🔵 ESP32 | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
A small floating buoy equipped with ESP32 + DS18B20 (water temperature) + pH probe + TDS meter + GPS. Logs coastal water quality data to SD card and transmits via BLE to a researcher's phone when nearby (e.g., from a kayak). Designed for marine biology students and coastal community monitoring.

**Tech Stack:**
- ESP32 + DS18B20 + analog pH probe + TDS meter + GPS + SD
- Waterproof enclosure (IP68)
- BLE bulk data download to Android
- SQLite database on phone per buoy

**Key Features:**
- GPS-stamped water quality readings
- 3-month data storage on SD card at 15-minute intervals
- BLE bulk download when within 30m of buoy
- Salinity estimation from TDS readings

---

### 61. Soil Carbon Monitor
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Estimates soil organic carbon content using a near-infrared spectroscopy approach — an LED array (850nm, 940nm, 1050nm) + photodiode sensor measures soil reflectance, from which a calibrated ML model estimates organic matter percentage.

**AI Component:**
Partial least squares regression model (trained on LUCAS soil spectral library) converts NIR reflectance at 3 wavelengths to estimated soil organic carbon %. Accurate to ±0.5% vs. lab analysis.

**Tech Stack:**
- Arduino Nano + NIR LED array + BPW34 photodiode
- ESP32 BLE
- Python-trained PLS model → TFLite
- Android app

**Key Features:**
- Field-deployable: insert probe, get reading in 30 seconds
- Calibration mode using known soil standards
- Carbon sequestration tracking over multiple growing seasons
- Export readings with GPS location as CSV

---

### 62. Lightning Strike Detector
**Hardware:** 🟢 Arduino | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
Uses the AS3935 Franklin lightning sensor IC connected to Arduino to detect electromagnetic pulses from lightning strikes within 40km radius. Estimates storm distance and discharge energy. ESP32 relays alerts to the phone app in real time via BLE. Designed for outdoor event managers, farmers, and outdoor enthusiasts.

**Tech Stack:**
- Arduino Nano + AS3935 lightning sensor
- ESP32 BLE
- Flutter app with storm distance display

**Key Features:**
- Strike distance estimation: 1–40km range
- Approaching storm alert: triggers when storm moves closer over 10 minutes
- Indoor safe distance advice: WHO/IEC lightning safety recommendations
- Strike frequency log: lightning events per hour during storms

---

### 63. Glacier Melt Monitor
**Hardware:** 🔵 ESP32 | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
A ruggedized sensor stake driven into glacier ice, measuring ablation (ice surface lowering) using a time-of-flight distance sensor (VL53L1X), air temperature, solar radiation (TSL2591), and wind speed (cup anemometer). ESP32 logs hourly readings to SD card. Data downloaded when researchers visit via BLE bulk transfer.

**Tech Stack:**
- ESP32 + VL53L1X + DS18B20 + TSL2591 + cup anemometer
- Solar + LiPo power system
- BLE bulk download
- Android app with ablation rate chart

**Key Features:**
- Ablation rate calculation: mm of ice lost per day
- Degree-day melt factor calibration per glacier type
- 1-year data storage at hourly resolution on SD card
- Multi-stake support: aggregate readings from 10+ stakes per field season

---

### 64. Urban Soundscape Mapper
**Hardware:** 🔵 ESP32 | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Walk-and-map urban acoustic environment monitor using ESP32 + SPH0645 MEMS microphone + GPS. Records averaged dB(A) levels with GPS coordinates to build a pedestrian-level noise pollution map of streets and parks stored offline.

**AI Component:**
Audio scene classifier identifies dominant sound sources (traffic, birds, construction, crowds) per GPS point, categorizing the sonic character of each location beyond just decibels.

**Tech Stack:**
- ESP32 + SPH0645 I2S microphone + NEO-6M GPS
- BLE to phone during walk
- Audio scene classifier (YAMNet TFLite)
- Flutter app with offline OSM map

**Key Features:**
- Real-time dB(A) display and GPS-tagged logging
- Sound source category overlay on map
- Quiet zone discovery: finds parks and streets below 55 dB(A)
- WHO noise pollution health risk annotation per zone

---

### 65. Avalanche Beacon Companion
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
A companion app for DIY avalanche educators that pairs with a custom ESP32 transmitter/receiver module broadcasting on 457kHz (educational simulation, not certified for use). Helps avalanche courses practice search and rescue techniques with directional signal strength visualization on the phone screen.

**Tech Stack:**
- ESP32 + 457kHz LC oscillator transmitter (educational)
- RSSI-based direction finding on receive mode
- Flutter app with signal strength compass

**Key Features:**
- Signal strength compass display for search practice
- Transmit/receive mode toggle
- Multiple buried transmitter simulation
- Audio guidance: increasing beep rate as signal strengthens

---

## 7. Robotics & Automation

---

### 66. Rover Control Center
**Hardware:** 🔴 RPi | **App:** 📱🍎 | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Full control and monitoring app for a Raspberry Pi-based ground rover. Live camera stream, joystick control, sensor telemetry (ultrasonic, IR line following, IMU), and autonomous mode toggle. All communication via local Wi-Fi hotspot hosted by the RPi.

**AI Component:**
Obstacle avoidance neural network running on Pi (RPi 4 with Coral USB accelerator or NCNN framework) provides autonomous navigation in unmapped environments using camera depth estimation.

**Tech Stack:**
- RPi 4 + Pi Camera + ROS2 or custom Python
- PicarX or custom chassis + motor drivers
- Local Wi-Fi AP on RPi
- Flutter app with virtual joystick + camera stream

**Key Features:**
- Manual joystick control with sub-100ms latency on local Wi-Fi
- Autonomous mode: follows waypoints on a local floor map
- Real-time sensor telemetry: battery, speed, obstacle distances
- Mission log: GPS or odometry-tracked route replay

---

### 67. Robotic Arm Teach Pendant
**Hardware:** 🔴 RPi | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
A phone-based teach pendant for a 6-DOF desktop robot arm (ROS2 controlled via RPi). The app provides joint angle sliders, Cartesian XYZ/RPY control, teach-and-playback recording, and a 3D kinematic preview of arm position before moving.

**Tech Stack:**
- RPi 4 + ROS2 (Humble) + servo/stepper motor drivers
- Local Wi-Fi WebSocket
- React Native with Three.js 3D arm preview
- Joint space + Cartesian control modes

**Key Features:**
- Teach mode: manually move arm, record waypoints, play back
- 3D kinematic preview: see simulated arm position before executing
- Collision zones: define Cartesian exclusion volumes
- G-code import for path following (laser etching, dispensing)

---

### 68. Drone Telemetry Dashboard
**Hardware:** 🔵 ESP32 | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Ground station telemetry app for MAVLink-compatible drones or custom ESP32-based drones. Connects via USB OTG or Wi-Fi. Displays altitude, speed, GPS position on an offline map, battery voltage, signal strength, and attitude (artificial horizon). Logs all telemetry to local storage.

**Tech Stack:**
- ESP32 MAVLink telemetry radio (SiK protocol)
- Android app with MAVLink parser
- Offline OSM map tiles
- SQLite telemetry log

**Key Features:**
- Offline map with drone position overlay
- Artificial horizon, compass, altitude tape displays
- Battery cell voltage monitoring per cell
- Post-flight telemetry replay and analysis

---

### 69. Autonomous Greenhouse Bot
**Hardware:** 🔴 RPi | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
A track or wheeled robot that autonomously navigates greenhouse rows to perform plant inspection. Pi Camera captures images of plants as the robot moves. AI classifies plant health per row, logging diseased plants to a map. The farmer's phone reviews the inspection report on the home Wi-Fi network.

**AI Component:**
YOLOv8 Small plant disease detector (trained on PlantDoc open-source dataset) classifies 38 disease types across 14 crop species at ~8 FPS on RPi 4 + Coral USB Accelerator.

**Tech Stack:**
- RPi 4 + Pi Camera v3 + Coral USB TPU
- Line-following or SLAM navigation
- Local MQTT telemetry
- Flutter inspection report app

**Key Features:**
- GPS/odometry-mapped disease location within greenhouse
- Per-crop disease prevalence report
- Autonomous daily inspection at scheduled time
- Alert if disease outbreak exceeds threshold in a row section

---

### 70. Pool Cleaning Robot Monitor
**Hardware:** 🔵 ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
A monitoring and control companion for a DIY underwater pool cleaning robot. ESP32 waterproof housing on robot provides Wi-Fi telemetry and manual override control. App shows coverage map of areas cleaned, battery status, debris collected estimate, and live camera feed for remote operation.

**Tech Stack:**
- ESP32 in IP68 housing + brushed motor ESCs + ultrasonic sensors
- Local Wi-Fi AP on robot
- Flutter app with pool map drawing
- Camera stream (OV2640 module)

**Key Features:**
- Pool boundary mapping: define pool shape in app for autonomous coverage
- Coverage heatmap: shows cleaned vs. uncleaned zones
- Manual override joystick for spot cleaning
- Battery warning with automatic surfacing behavior

---

### 71. Exoskeleton Rehabilitation Controller
**Hardware:** 🔴 RPi | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Controls a 3D-printed lower limb exoskeleton assist device for stroke rehabilitation. RPi manages servo actuation timing based on EMG surface signals from the patient's leg. The physical therapist's phone app programs exercise protocols and reviews session performance.

**AI Component:**
EMG-triggered assistance: ML model detects patient's intended leg movement from surface EMG signals and triggers the exoskeleton actuators in sync, providing assist-as-needed therapy that adapts to patient effort level.

**Tech Stack:**
- RPi 4 + MyoWare EMG sensors + PCA9685 servo driver
- Bluetooth control from therapist phone
- TFLite EMG intent classifier
- Therapy session log in Flutter app

**Key Features:**
- Assist-as-needed mode: robot helps only when patient struggles
- Session log: ROM (range of motion) per repetition
- Exercise protocol library: 15 standard rehabilitation exercises
- Patient progress dashboard: improvements in EMG symmetry over weeks

---

### 72. Smart Conveyor Belt Monitor
**Hardware:** 🔵 ESP32 | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Monitors a production conveyor belt using encoder (belt speed), load cell (item weight), IR counter (item count per minute), and vibration sensor (belt health). ESP32 logs all metrics to SD card and transmits real-time KPIs to the factory floor manager's phone.

**AI Component:**
Anomaly detection model identifies belt misalignment (asymmetric vibration signature), overloading events, and drive motor degradation from current draw patterns, providing predictive maintenance alerts.

**Tech Stack:**
- ESP32 + encoder + HX711 + IR sensors + ADXL345
- Local Wi-Fi dashboard
- Isolation Forest anomaly detector (scikit-learn → ONNX → phone)
- Android KPI dashboard

**Key Features:**
- Items per minute throughput display
- Weight variance monitoring for package filling QC
- Belt speed deviation alert (±2% from setpoint)
- Shift production summary with totals and downtime log

---

### 73. Automated Chicken Coop
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
Smart chicken coop automation using Arduino + ESP32. Controls automatic door (servo motor, opens at sunrise/closes at sunset via RTC + LDR), chicken waterer heater relay (prevents freezing), interior light relay, and ventilation fan. Monitors temperature (DS18B20) and CO2 (MH-Z19B). App shows coop status and allows manual overrides.

**Tech Stack:**
- Arduino Mega + ESP32 + DS3231 RTC + servo + relays
- Local Wi-Fi REST API
- Flutter app
- Sunrise/sunset algorithm (offline)

**Key Features:**
- Automatic door with solar position algorithm (no internet)
- Freeze protection: waterer heater activates below 2°C
- Predator alert: PIR sensor inside coop triggers alert if detected after door closed
- Egg collection reminder based on average flock laying time

---

### 74. RC Car Telemetry Logger
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Onboard data logger for RC racing cars. Arduino reads IMU (MPU-6050), GPS, motor RPM (hall effect), battery voltage, and motor current. ESP32 transmits live telemetry to the driver's phone. Logs all data to SD card for post-race analysis.

**Tech Stack:**
- Arduino Nano + MPU-6050 + NEO-6M GPS + INA219 + SD card
- ESP32 BLE streaming
- Android app with live race telemetry display
- Post-race lap analysis with map overlay

**Key Features:**
- Live G-force display during cornering
- Lap timer with GPS-triggered start/finish line
- Battery efficiency dashboard: current draw vs. speed correlation
- Post-race sector time analysis with map

---

### 75. Antenna Rotator Controller
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Controls a ham radio or satellite tracking antenna rotator using DC motors with encoder feedback. Arduino maintains azimuth and elevation positions with closed-loop PID control. Phone app shows compass bearing, elevation angle, and allows manual pointing or automatic satellite tracking based on TLE data calculated offline.

**Tech Stack:**
- Arduino Mega + encoder + L298N motor driver
- HC-05 Bluetooth
- Android app with SGP4 orbital propagator (offline)
- Pre-loaded satellite TLE database

**Key Features:**
- Manual AZ/EL control with joystick interface
- Satellite pass prediction and auto-tracking (SGP4 runs on phone, offline)
- Home position calibration
- Wind speed safety interlock: holds position in high wind

---

## 8. Energy & Utilities

---

### 76. Solar MPPT Monitor
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
Monitors a DIY or commercial solar MPPT charge controller using INA219 voltage/current monitors on panel, battery, and load rails. ESP32 logs all power flows and transmits to the phone app. Calculates daily energy yield, battery state of charge, and panel efficiency.

**Tech Stack:**
- Arduino Nano + INA219 × 3 (panel/battery/load)
- ESP32 BLE
- Flutter app with power flow Sankey diagram
- SQLite 30-day energy log

**Key Features:**
- Real-time power flow diagram: panel → MPPT → battery → load
- Daily/monthly energy yield charts
- Battery state-of-charge estimation (Coulomb counting)
- Panel soiling alert: efficiency drops below expected for current conditions

---

### 77. Home Generator AutoStart
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
Automated generator start/stop controller using Arduino monitoring grid voltage (via potential divider transformer) and controlling generator start relay, transfer switch relay, and shutdown relay. ESP32 provides phone app status updates via BLE. Starts generator automatically on grid loss; shuts down when grid restores.

**Tech Stack:**
- Arduino Uno + AC voltage sensor (ZMPT101B) + relays
- ESP32 BLE
- Flutter app

**Key Features:**
- Automatic start on grid loss (configurable delay: 5–60 seconds)
- Automatic transfer switch control
- Generator runtime logger (hours tracking for maintenance)
- Manual start/stop from app
- Low fuel sensor integration (optional float switch)

---

### 78. Smart Meter Pulse Logger
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Non-invasive energy monitoring by reading the LED pulse output on standard electricity meters (1000 pulses/kWh is typical). Arduino counts pulses via photodiode + comparator and calculates power consumption in watts and kWh. HC-05 Bluetooth sends live data to the phone app showing real-time power use.

**Tech Stack:**
- Arduino Nano + OPT101 photodiode + comparator circuit
- HC-05 Bluetooth
- Android app
- 30-day energy log in SQLite

**Key Features:**
- Real-time watts and cumulative kWh display
- Hourly power profile chart
- Appliance identification: plug in/unplug major appliances to see power delta
- Electricity cost calculator with configurable tariff rate

---

### 79. Wind Turbine Performance Logger
**Hardware:** 🔵 ESP32 | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Monitors a small DIY wind turbine using anemometer (wind speed), hall effect (RPM), INA219 (output power), and accelerometer (vibration/yaw). ESP32 logs all data to SD card and transmits daily summary to the phone. AI calculates CP (power coefficient) and compares actual vs. theoretical Betz-limit performance.

**AI Component:**
Wind speed to expected power curve model: learns the turbine's specific power curve over 30 days of data. Detects blade pitch degradation or icing events when actual output drops below the learned curve.

**Tech Stack:**
- ESP32 + anemometer + hall effect + INA219 + ADXL345
- SD card data logger
- BLE bulk download
- Android app with power curve chart

**Key Features:**
- Real-time CP efficiency display
- 30-day energy yield and capacity factor
- Turbine fault detection from vibration signatures
- Wind rose diagram from on-site wind data

---

### 80. DIY UPS Monitor
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Monitors a DIY or commercial UPS (uninterruptible power supply) battery system using INA219 (charge/discharge current), voltage divider (battery bank voltage), and temperature sensor. Arduino calculates state of charge, cycle count, and estimated runtime remaining. BLE to phone shows UPS health.

**Tech Stack:**
- Arduino Nano + INA219 + NTC thermistor + HC-05
- Android app
- Battery model (Peukert equation) running on phone

**Key Features:**
- State of charge estimation with Peukert correction for discharge rate
- Estimated runtime remaining at current load
- Battery cycle count and capacity fade tracking
- Temperature-compensated capacity estimation

---

### 81. Smart Rainwater Harvesting Controller
**Hardware:** 🔵 ESP32 | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Manages a home rainwater harvesting system: monitors tank levels (JSN-SR04T ultrasonic), turbidity (TSD-10 sensor), pump relay control, and valve control for first-flush diverter. App shows current tank volume in liters, quality indicators, and pump control.

**Tech Stack:**
- ESP32 + JSN-SR04T + turbidity sensor + relay board
- Local Wi-Fi REST API
- Android app

**Key Features:**
- Tank volume in liters calculated from level + tank dimensions
- Turbidity monitoring: indicates when tank water is suitable for garden use
- First-flush diverter auto-valve: discards first 10L of rainfall (most polluted)
- Overflow prevention: auto-pump-out when tank reaches 95%

---

### 82. EV Battery Pack Analyzer
**Hardware:** 🔴 RPi | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Cell-level battery pack monitoring for DIY electric vehicle or e-bike builds. RPi reads per-cell voltage and temperature via a BMS (Battery Management System) over CAN bus (MCP2515 module). The phone app shows per-cell balance status, capacity, and impedance estimates.

**AI Component:**
Cell state-of-health estimator: RPi-based electrochemical impedance spectroscopy (EIS) emulation from pulse-response data estimates each cell's internal resistance and capacity fade relative to nominal specs.

**Tech Stack:**
- RPi 4 + MCP2515 CAN controller + BMS with CAN output
- Python BMS data parser
- Local Flask API
- Android app with cell-level heatmap visualization

**Key Features:**
- Per-cell voltage and temperature heatmap
- Pack imbalance detection and balancing recommendation
- State-of-health % per cell
- Charge/discharge cycle efficiency tracking

---

## 9. Education & STEM Labs

---

### 83. Arduino Oscilloscope
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Turns Arduino Uno into a simple 1-channel oscilloscope sampled at 10kHz via analog input. Bluetooth serial transmits samples to the phone app which renders the waveform in real time. Useful for STEM students exploring basic electronics, checking PWM signals, and visualizing sensor outputs.

**Tech Stack:**
- Arduino Uno (ADC at max sample rate)
- HC-05 Bluetooth
- Android app with oscilloscope renderer
- Triggering, timebase, and voltage scale controls

**Key Features:**
- 0–5V range, 10kHz sample rate (suitable for audio frequencies)
- Adjustable timebase (1ms/div to 100ms/div)
- Edge triggering: rising/falling edge sync
- Measurement readouts: Vpp, frequency, duty cycle

---

### 84. Chemistry Lab Data Logger
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Multi-channel sensor data logger for high school and university chemistry labs. Records temperature, pH, conductivity, and light absorbance simultaneously during experiments. Arduino collects data; BLE transmits live values to the phone, which renders lab-quality graphs and exports CSV for analysis.

**Tech Stack:**
- Arduino Mega + multiple sensor inputs
- HC-05 Bluetooth
- Android app with multi-channel graph
- CSV export for spreadsheet analysis

**Key Features:**
- Up to 8 simultaneous channels at 10Hz sample rate
- Named channel labels per experiment
- Lab notebook integration: annotate events on the timeline
- Export formatted lab report with graphs as PDF

---

### 85. Physics Pendulum Analyzer
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Uses a photogate (IR beam) and Arduino to time pendulum swings with microsecond precision. Phone app calculates period, frequency, gravitational acceleration (g), and damping coefficient from the timing data. Suitable for high school and university physics experiments.

**Tech Stack:**
- Arduino Uno + IR photogate (emitter + phototransistor)
- HC-05 Bluetooth
- Android app with pendulum analysis charts
- Local g-value calculation from period and length

**Key Features:**
- Measures g to ±0.01 m/s² accuracy
- Damping envelope fitting: exponential decay visualization
- Period vs. length relationship experiment module
- Automated report: tables and graphs formatted for lab submission

---

### 86. Spectrometer Educational Kit
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
A paper spectrometer (DVD grating + 3D-printed slit housing) with a CMOS camera module capturing spectral patterns. Arduino processes the image column brightness profile to extract wavelength vs. intensity. App displays absorption/emission spectra for flame tests, solution analysis, and light source characterization.

**AI Component:**
Spectral pattern classifier identifies chemical elements from their characteristic emission line positions — sodium doublet (589nm), copper (blue-green), potassium (violet) — useful for flame test lab exercises.

**Tech Stack:**
- Arduino Uno + OV7670 CMOS camera module
- HC-05 Bluetooth
- Android spectrogram renderer
- TFLite element classifier (trained on NIST spectral database)

**Key Features:**
- Wavelength-calibrated spectral display (400–700nm visible range)
- Element library: 30 common elements with reference spectra
- Overlay comparison: measured vs. reference spectrum
- Absorption spectrum mode for solution concentration estimation (Beer-Lambert)

---

### 87. Robot Maze Solver Visualizer
**Hardware:** 🔴 RPi | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
A maze-solving robot (RPi + ultrasonic sensors + motor drivers) that maps the maze as it navigates and streams the discovered map to the phone app. Students can visualize the exploration algorithm (DFS, BFS, or A*) in real time as the robot makes decisions.

**AI Component:**
Reinforcement learning agent (Q-learning) trained in simulation deployed on RPi, demonstrating how RL improves maze-solving efficiency over random wall-following strategies. Students can compare RL vs. algorithmic approaches.

**Tech Stack:**
- RPi 3B+ + HC-SR04 + TB6612FNG motor driver
- Local Wi-Fi WebSocket telemetry
- Q-learning agent in Python
- Flutter app with live maze map rendering

**Key Features:**
- Live maze discovery map streaming to phone
- Algorithm selector: random, right-hand rule, A*, Q-learning
- Decision log: see robot's sensor readings and decision at each step
- Performance comparison: Q-learning improvement over episodes

---

### 88. Seismograph DIY
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
A sensitive accelerometer-based seismograph using ADXL355 high-precision MEMS accelerometer (low noise floor) on Arduino, logging earth vibration data to SD card. ESP32 transmits real-time waveforms to the phone app. Sensitive enough to detect traffic vibration, footsteps nearby, and distant magnitude 5+ earthquakes.

**Tech Stack:**
- Arduino Nano + ADXL355 + SD card
- ESP32 real-time streaming via BLE
- Android app with seismogram display
- Geophone sensor alternative (SM-24)

**Key Features:**
- 3-axis seismogram display (Z, N-S, E-W)
- Bandpass filter settings: microseismic, teleseismic, local event filters
- Event detection: threshold-triggered recording to SD
- Compare with nearest USGS seismometer station (manual data input)

---

### 89. Aerodynamics Wind Tunnel Monitor
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Sensor array for an educational DIY wind tunnel. Pitot tubes + MPX4250 differential pressure sensors measure flow velocity at multiple tunnel cross-section points. Arduino samples all sensors simultaneously; phone app displays the velocity profile map across the tunnel cross-section and calculates Reynolds number.

**Tech Stack:**
- Arduino Mega + MPX4250 differential pressure sensors × 9 (3×3 grid)
- HC-05 Bluetooth
- Android app with velocity profile visualization
- Reynolds number and Mach number calculators

**Key Features:**
- 9-point velocity profile map in real time
- Bernoulli verification: compares Pitot vs. static pressure measurements
- Flow visualization: color-coded velocity map
- Drag force estimation from pressure integration

---

### 90. Raspberry Pi Weather Station
**Hardware:** 🔴 RPi | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
A fully functional personal weather station using RPi with BME280 (temp/humidity/pressure), anemometer, wind vane, rain gauge, UV sensor (VEML6075), and tipping bucket rain gauge. All data served over local Wi-Fi to the phone app with historical graphing, no internet required.

**Tech Stack:**
- RPi 3B+ or Zero 2W
- Python GPIO sensors + ADC (MCP3008)
- Local Flask REST API + WebSocket
- Flutter app
- SQLite weather database (months of data)

**Key Features:**
- Complete WMO-standard surface weather observation set
- 30-day historical charts for all variables
- Severe weather alerts: gust alarm, rainfall rate alarm
- Wind rose diagram from local wind data

---

## 10. Specialty & Creative

---

### 91. Smart Telescope Controller
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
GoTo telescope mount controller using stepper motors (NEMA17 + DRV8825) for RA and Dec axes, Arduino for motor control, ESP32 for Wi-Fi. Phone app replaces the hand controller with a star catalogue of 10,000+ objects, plate-solving alignment, and touch-to-slew functionality — all offline.

**Tech Stack:**
- Arduino Mega + DRV8825 × 2 + NEMA17 motors
- ESP32 Wi-Fi server
- Offline star catalogue (Yale Bright Star Catalog, Messier, NGC)
- Flutter app with star map (offline ephemeris)
- Plate solver (astrometry.net algorithms locally)

**Key Features:**
- 10,000+ object catalogue (stars, nebulae, galaxies, planets)
- 3-star alignment procedure (offline)
- Tracking rate: sidereal, solar, lunar
- Offline planet position calculation (VSOP87 algorithm)

---

### 92. Musical Instrument Tuner + Analyzer
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Precision musical instrument tuner and acoustic analyzer using Arduino + MAX9814 microphone amplifier. Phone app performs FFT pitch detection with ±0.1 cent accuracy, displays harmonic spectrum, and identifies playing style characteristics for strings, brass, and woodwind instruments.

**AI Component:**
Instrument tone quality classifier: analyzes harmonic content, intonation consistency, and vibrato characteristics across a 5-second phrase. Gives qualitative feedback on tone production — overly bright, too breathy, inconsistent intonation.

**Tech Stack:**
- Arduino Nano + MAX9814 microphone
- Bluetooth audio data streaming (averaged FFT, not raw audio)
- Android chromatic tuner + spectrum display
- TFLite tone quality classifier

**Key Features:**
- Chromatic tuner with 0.1 cent precision
- Full harmonic series display (up to 16th partial)
- Intonation statistics: pitch deviation over a practice session
- Vibrato analysis: rate (Hz) and depth (cents)

---

### 93. Escape Room Puzzle Controller
**Hardware:** 🔵 ESP32 | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Game master app and puzzle controller for physical escape room puzzles. ESP32 controls lock relays, LED feedback, sound effects (DFPlayer Mini), and RFID puzzle triggers. The game master's phone app shows puzzle completion status, controls hints, adjusts timer, and triggers finale sequences — all offline on local Wi-Fi.

**Tech Stack:**
- ESP32 + RC522 RFID + relay board + DFPlayer Mini
- Local Wi-Fi WebSocket
- React Native game master app
- Puzzle state machine in ESP32 firmware

**Key Features:**
- Drag-and-drop puzzle sequence designer in the app
- Game master dashboard: all puzzle statuses at a glance
- Hint delivery: phone sends audio hint via DFPlayer
- Timer control: add/remove time, freeze timer remotely
- Multi-room: up to 10 ESP32 puzzle nodes per game master app

---

### 94. DIY Lie Detector (EDA Monitor)
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Electrodermal activity (EDA/GSR) monitor for biofeedback and stress research. Two finger electrodes measure skin conductance using Arduino ADC. Phone app displays real-time EDA signal, arousal level score, and event markers. Designed for educational demonstrations and relaxation biofeedback, not as a forensic lie detector.

**AI Component:**
Arousal event detector: identifies EDA skin conductance responses (SCR) from the tonic baseline using a peak-detection algorithm, counting significant stress responses per minute.

**Tech Stack:**
- Arduino Nano + 10KΩ bridge + finger electrodes
- HC-05 Bluetooth
- Android real-time EDA graph
- SCR peak detector algorithm

**Key Features:**
- Tonic EDA (arousal baseline) and phasic EDA (event responses) separated
- Stress session score based on SCR frequency
- Relaxation training mode: biofeedback with visual calm indicator
- Event marker: tap screen to log external events on the trace

---

### 95. Interactive LED Art Installation
**Hardware:** 🔴 RPi | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
A large-scale interactive LED art installation where an RPi controls hundreds or thousands of individually addressable WS2812B LEDs across a physical structure. Phone app (for visitors or artist) selects generative art algorithms, music-reactive modes, or custom palette schemes — all computed locally on the Pi.

**Tech Stack:**
- RPi 4 + rpi_ws281x library + PWM driver
- Local Wi-Fi (RPi hotspot)
- 500–5000 WS2812B LEDs
- Web app served from RPi (no phone app install needed)

**Key Features:**
- 50+ built-in generative algorithms: plasma, fire, wave, cellular automata
- Music reactive mode: FFT from Pi microphone drives color/intensity
- Custom palette designer via phone browser
- Multi-panel sync: multiple LED matrices driven in sync from one Pi

---

### 96. Smart Film Darkroom Controller
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Precision darkroom timer and environment controller for analog film photography. Arduino controls safelight relay, enlarger relay (via foot pedal input), temperature control for chemistry baths, and runs precise test strip / dodging / burning timer sequences. Phone app is the control and logging interface.

**Tech Stack:**
- Arduino Uno + DS18B20 + relay board + OLED display
- HC-05 Bluetooth
- Android darkroom timer app

**Key Features:**
- Split-grade printing timer with magenta/cyan filter sequences
- Chemistry temperature monitor with alert (±0.5°C precision)
- Session log: exposure times, f-stops, paper grades per print
- Tone curve calculator for dodging and burning time fractions

---

### 97. Cosplay Servo Animator
**Hardware:** 🟢 Arduino | **App:** 📱🍎 | **Tags:** 📴 Offline

**What it does:**
Controls animatronic elements in cosplay props — moving wings, jaw movement, eye mechanisms, fin articulation — using up to 8 servos per Arduino. Phone app creates servo animation sequences with keyframe timeline editor, triggers them from phone button presses, and saves animations for offline playback on the device.

**Tech Stack:**
- Arduino Mega + PCA9685 16-channel servo driver
- HC-05 Bluetooth
- Flutter animation sequencer app
- EEPROM animation storage on Arduino

**Key Features:**
- Keyframe timeline editor: set servo position per keyframe
- Looping animation playback on device without phone
- Trigger buttons: assign servo animations to 8 phone buttons
- Mirror mode: symmetric servo pairs move together

---

### 98. Custom Mechanical Keyboard Analyzer
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 🤖 AI · 📴 Offline

**What it does:**
Connects to a custom mechanical keyboard via USB serial. Logs keystrokes (no content — only key IDs and timing), analyzes typing dynamics (WPM, keystroke rhythm, key velocity, error rate by finger), and provides a biometric typing profile.

**AI Component:**
Typing dynamics classifier builds a unique user behavioral profile from keystroke timing patterns. Can detect when a different user is typing (different rhythm signature) — a form of behavioral authentication.

**Tech Stack:**
- Arduino Pro Micro (USB HID device) as keyboard tap
- USB serial to Android phone
- Android app for typing analytics
- TFLite user authentication model

**Key Features:**
- WPM trending over sessions
- Finger heatmap: which fingers are slowest or make most errors
- Ergonomic risk score: flags excessive same-finger consecutive use
- Behavioral authentication mode: alerts if typing dynamics change

---

### 99. Smart Herb Drying Rack
**Hardware:** 🟢🔵 Arduino + ESP32 | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
Monitors and controls a herb drying rack for culinary herbs or cannabis cultivation. Sensors track temperature, humidity, VPD, and airflow velocity (anemometer). Arduino controls fan speed (PWM) and a dehumidifier relay to maintain ideal drying conditions. Phone app tracks drying progress and sends completion alert.

**Tech Stack:**
- Arduino Nano + DHT22 + anemometer + PWM fan + relay
- ESP32 BLE
- Android app
- VPD calculator (offline formula)

**Key Features:**
- VPD-based drying protocol: different conditions per drying stage
- Per-herb drying profiles: rosemary, lavender, basil, etc.
- Weight-loss estimation via scheduled manual weigh-ins
- Terpene preservation mode: lower temperature, longer drying profile

---

### 100. Vintage Clock Restoration Smart Module
**Hardware:** 🟢 Arduino | **App:** 📱 Android | **Tags:** 📴 Offline

**What it does:**
A retrofit smart module for vintage mechanical or electric clocks. Arduino + DS3231 RTC drives the clock's motor mechanism with precise timing pulses. HC-05 Bluetooth lets the phone app synchronize time, configure strike patterns, adjust pendulum beat correction, and monitor long-term accuracy drift. Keeps the vintage clock accurate to ±1 second per year.

**Tech Stack:**
- Arduino Nano + DS3231 RTC (±2 ppm accuracy) + motor driver
- HC-05 Bluetooth
- Android app with clock accuracy graph

**Key Features:**
- Time sync from phone with one tap (phone clock → Arduino RTC)
- Drift compensation: manually log time error and app calculates correction factor
- Strike pattern editor: customize Westminster chime sequences
- Power failure recovery: RTC battery backup restores correct time automatically

---

## Summary Table

| Category | Count | Primary Hardware |
|----------|-------|-----------------|
| Home Automation | 15 | ESP32, RPi |
| Agriculture & Plants | 10 | ESP32, Arduino, RPi |
| Health & Wearables | 10 | Arduino, ESP32 |
| Security & Safety | 10 | ESP32, RPi |
| Industrial & Workshop | 10 | RPi, ESP32, Arduino |
| Environmental Monitoring | 10 | ESP32, Arduino |
| Robotics & Automation | 10 | RPi, ESP32 |
| Energy & Utilities | 7 | ESP32, Arduino, RPi |
| Education & STEM | 8 | Arduino, RPi |
| Specialty & Creative | 10 | Arduino, RPi, ESP32 |
| **Total** | **100** | |

---

## Hardware Quick-Start Reference

### Arduino — Best For
- Analog sensor reading (ADC)
- Precise PWM control (motors, dimmers)
- Real-time pulse counting (encoders, geiger)
- Low-level hardware timing requirements
- Simple standalone offline logic

### ESP32 — Best For
- BLE + Wi-Fi connectivity
- Offline mesh networking (ESP-NOW)
- Edge ML inference (TFLite Micro)
- Battery-powered IoT nodes
- HTTP/WebSocket local servers

### Raspberry Pi — Best For
- Computer vision (OpenCV, YOLO)
- Linux-based ML inference (TFLite, ONNX, PyTorch)
- Multi-device orchestration (MQTT broker)
- Database hosting (SQLite, InfluxDB)
- Complex multi-sensor fusion

---

## Recommended Libraries & Frameworks

| Task | Library | Hardware |
|------|---------|---------|
| BLE Server | NimBLE-Arduino | ESP32 |
| Mesh Networking | ESP-NOW | ESP32 |
| Local MQTT | Mosquitto or tiny-mqtt | RPi / ESP32 |
| Local HTTP API | ESPAsyncWebServer | ESP32 |
| Local HTTP API | Flask | RPi |
| Edge ML | TFLite Micro | Arduino / ESP32 |
| Edge ML | TFLite / ONNX Runtime | RPi |
| Time Series DB | InfluxDB OSS 1.x | RPi |
| Offline Maps | flutter_map + mbtiles | Phone |
| Offline ML | TensorFlow Lite | Phone (Android/iOS) |
| IMU Sensor Fusion | Madgwick Filter | Arduino / ESP32 |
| Addressable LEDs | FastLED | Arduino / ESP32 |

---

*100 Curated IoT + AI + Offline-First Projects · Arduino · ESP32 · Raspberry Pi · April 2026*
