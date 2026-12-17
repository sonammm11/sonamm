---
title: Project 01 — Blink
---

# Project 01 — Blink

_Easy communication through Wi-Fi_

---

## Overview

This project is about creating a small wireless device that lets two people send quick, predefined messages without needing a phone.

I wanted to build Blink because in places like classrooms or study halls, phones can be distracting or not allowed, yet you still want a quiet way to check in with a friend.

Using two ESP32 boards connected over Wi-Fi / ESP-NOW, the device lets you scroll through short preset messages using physical buttons and send one with a single click. When a message arrives, an LED flashes and the message appears right on the screen.

<img src="https://raw.githubusercontent.com/sonammm11/sonamm/main/docs/documentation/prototype_blink.webp" alt="Blink Prototype Concept" width="450">

*Blink handheld prototype concept featuring a recessed OLED display, tactile navigation buttons, and a status indicator.*

---

## System Flowchart

<img src="https://raw.githubusercontent.com/sonammm11/sonamm/main/docs/documentation/flowchart.jpeg" alt="Blink System Flowchart" width="450">

*System state flow showing ESP32 initialization, ESP-NOW connection, button navigation, message transmission, and incoming LED/OLED alerts.*

---

## Research & References

Before wiring the circuit and designing the enclosure, I researched peer-to-peer wireless protocols, I2C OLED addressing, and ESP32 GPIO pull-up pin behavior:

- **Wireless Protocol:** [Espressif ESP-NOW User Guide](https://documentation.espressif.com/esp-now/master/User_Guide.md) — Studied peer-to-peer packet structure and direct MAC-address pairing without needing a Wi-Fi router.
- **ESP-NOW Arduino Implementation:** [Random Nerd Tutorials — ESP-NOW with ESP32](https://randomnerdtutorials.com/esp-now-esp32-arduino-ide/) — Referenced `esp_now_add_peer()`, `esp_now_send()`, and receive callback handling (`OnDataRecv`).
- **OLED Display Integration:** [Random Nerd Tutorials — ESP32 SSD1306 OLED Display](https://randomnerdtutorials.com/esp32-ssd1306-oled-display-arduino-ide/) — Verified I2C wiring (`GPIO 21` SDA / `GPIO 22` SCL) and `0x3C` screen initialization.
- **GPIO & Button Wiring:** [ESP32 Push Button & Internal Pull-Up Guide](https://www.youtube.com/watch?v=vrCNs3y4ddQ) — Checked internal pull-up pin behavior (`INPUT_PULLUP`) and strapping pin precautions before assigning button GPIOs.

<!-- ADD IMAGE HERE: Screenshots of ESP32 pinout diagram and reference research -->

---

## Materials & Design

### Bill of Materials (Per Unit)
- **Microcontroller:** ESP32 Development Board (2.4 GHz Wi-Fi / ESP-NOW)
- **Display:** 0.96-inch I2C OLED Display (128×64 pixels)
- **Inputs:** 4× Tactile Push Buttons (Up, Down, Send, Acknowledge)
- **Indicator:** 1× 5mm LED + 1× 220Ω Current-Limiting Resistor
- **Prototyping & Power:** Breadboard, jumper wires, Micro-USB cable, and 3.7V LiPo battery pack
- **Enclosure:** Custom 3D-printed pocket housing

### Design Choices
- **Direct Device-to-Device Communication (ESP-NOW):** Instead of needing a Wi-Fi router, internet access, or a companion phone app, Blink uses ESP-NOW so two ESP32 boards communicate directly with low latency.
- **Tactile Button Navigation:** Four physical buttons make scrolling through preset messages and sending them quick and distraction-free without looking at a phone screen.
- **Silent Visual Feedback:** Pairing a flashing status LED with a high-contrast OLED screen makes incoming messages immediately noticeable in quiet spaces like classrooms or study halls.

<!-- ADD IMAGE HERE: Photo of laid-out hardware components -->

---

## Circuit Diagram & Wiring

<!-- ADD IMAGE HERE: Circuit wiring diagram -->

### Pinout Connections
| Component | Component Pin | ESP32 Pin | Function |
| :--- | :--- | :--- | :--- |
| **0.96" OLED (I2C)** | `VCC` / `GND` | `3V3` / `GND` | 3.3V power and common ground |
| **0.96" OLED (I2C)** | `SDA` / `SCL` | `GPIO 21` / `GPIO 22` | I2C display data and clock lines |
| **Status LED** | Anode (`+`) / Cathode (`-`) | `GPIO 2` (via **220Ω**) / `GND` | Flashes when a new message arrives |
| **Button 1 (Up)** | Signal / Ground | `GPIO 12` / `GND` | Scrolls up (`INPUT_PULLUP`) |
| **Button 2 (Down)** | Signal / Ground | `GPIO 14` / `GND` | Scrolls down (`INPUT_PULLUP`) |
| **Button 3 (Send)** | Signal / Ground | `GPIO 27` / `GND` | Sends highlighted message (`INPUT_PULLUP`) |
| **Button 4 (Acknowledge)** | Signal / Ground | `GPIO 26` / `GND` | Clears alert & stops LED blink (`INPUT_PULLUP`) |

### How the Circuit Works
- **Common Ground Rail:** All four buttons, the LED cathode, and the OLED ground share a single `GND` bus so every signal references 0V reliably.
- **Internal Pull-Up Resistors:** The ESP32 enables internal pull-ups on `GPIO 12`, `GPIO 14`, `GPIO 27`, and `GPIO 26`. Each pin reads `HIGH` (3.3V) when idle and drops to `LOW` (0V) when pressed to ground.
- **Current Protection:** A **220Ω resistor** sits in series between `GPIO 2` and the status LED to limit current and protect both the LED and the microcontroller pin.

---

## How Everything Works (System Breakdown)

### 1. Wireless Communication (ESP-NOW)
Blink uses **ESP-NOW**, a connectionless 2.4 GHz wireless protocol developed by Espressif. Instead of connecting to a Wi-Fi router or needing internet access, each ESP32 identifies its partner using a hardcoded 6-byte **MAC address**. When the user presses **Send**, the transmitter packages the selected string into a lightweight data structure and broadcasts it directly to the peer MAC address with millisecond latency.

### 2. Display & User Interface (`0.96" I2C OLED`)
The 128×64 OLED screen communicates with the ESP32 over the **I2C protocol** using only two data pins: `GPIO 21` (`SDA` for data) and `GPIO 22` (`SCL` for clock pulses), operating at I2C address `0x3C`.
- **Idle / Menu Mode:** Displays a vertical list of predefined messages (e.g., *"Need help?"*, *"On my way"*, *"Free to talk?"*, *"Take a break"*) with an inverted highlight bar showing the currently selected option.
- **Incoming Alert Mode:** Overrides the menu to display the incoming text clearly until acknowledged.

### 3. Tactile Input System (`4 Push Buttons`)
Each tactile switch connects a dedicated GPIO pin (`12`, `14`, `27`, `26`) directly to `GND`. By enabling the ESP32's internal pull-up resistors (`INPUT_PULLUP`), each pin stays held at `HIGH` (3.3V) until pressed, dropping cleanly to `LOW` (0V). Software debouncing prevents accidental double-clicks when scrolling or sending.

### 4. Visual Notification (`GPIO 2 Status LED`)
Because Blink is built for quiet study halls and classrooms, it avoids loud buzzers. When `OnDataRecv()` triggers on the receiving ESP32, `GPIO 2` toggles `HIGH` and `LOW` through a **220Ω current-limiting resistor** to blink a 5mm LED until the user presses the **Acknowledge** button (`GPIO 26`).

---

## Outer Enclosure & Industrial Design

### From Sketch to Concept
I started by sketching a compact, pager-inspired handheld form factor that keeps the 0.96" OLED screen recessed for protection, groups the navigation and action buttons for comfortable thumb control, and includes a dedicated power switch, status LED indicator, and corner keychain loop for everyday portability.

<img src="https://raw.githubusercontent.com/sonammm11/sonamm/main/docs/documentation/sketch.jpg" alt="Initial Hand-Drawn Sketch of Blink Enclosure" width="320">
<img src="https://raw.githubusercontent.com/sonammm11/sonamm/main/docs/documentation/prototype_blink.webp" alt="Blink Outer Enclosure Render" width="320">

*Left: Initial hand-drawn layout sketch showing button placement and keychain loop. Right: Outer enclosure render showing the screen window and button layout.*

### Final Clean Enclosure & Internal Hardware Layout
To keep the exterior minimalist, the final outer shell removes molded text labels in favor of clean tactile iconography. Inside, the housing is partitioned to hold the ESP32 board, 0.96" I2C OLED display, four tactile push buttons, 5mm status LED with a 220Ω resistor, and a 3.7V LiPo battery pack.

### 3D Enclosure Design (Tinkercad)

I modeled a pager-style enclosure for **Blink 2026** in Tinkercad with a 2 mm wall thickness, a recessed OLED screen window, a status LED pinhole, and six tactile button cutouts.

![Blink 2026 3D Enclosure](Blink_%203D.png)
 *3D model of the Blink 2026 enclosure showing the recessed OLED screen, status LED pinhole, and 6-button layout.*
 ---

## Firmware & Code

### Key Logic
1. **MAC Address Pairing:** Each ESP32 registers the peer board's Wi-Fi MAC address at startup using `esp_now_add_peer()`.
2. **Menu Navigation:** Pressing **Up** or **Down** updates the selected index in an array of preset messages (*"Need help?"*, *"On my way"*, *"Free to talk?"*, *"Take a break"*) and refreshes the OLED screen.
3. **Send & Receive Callbacks:** Pressing **Send** transmits the selected string via `esp_now_send()`. When the receiving unit triggers `OnDataRecv()`, it displays the incoming text and blinks `GPIO 2` until **Acknowledge** is pressed.

<!-- ADD IMAGE HERE: Arduino IDE code and Serial Monitor screenshots -->

---

## Prototyping, Testing & Troubleshooting

### Step-by-Step Verification
1. **System Architecture:** Mapped out the state machine and user interaction flow in the system flowchart.
2. **MAC Address Discovery:** Uploaded a MAC-reader sketch to both ESP32 boards and logged their hardware addresses in the Arduino Serial Monitor.
3. **Breadboard Prototype:** Wired the OLED, 4 buttons, and status LED on a breadboard and verified two-way message delivery between Unit A and Unit B.
4. **Troubleshooting & Fixes:**
   - *Issue:* Holding the **Up** button (`GPIO 12`) while plugging in USB prevented the ESP32 from booting properly because `GPIO 12` is a flash-voltage strapping pin.
   - *Fix:* Added a startup delay and documented releasing all buttons during power-on so the board boots reliably.

<!-- ADD IMAGE HERE: Breadboard wiring photos, OLED screen tests, and working prototype photos -->
