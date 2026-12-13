---
title: Project 01 — Blink
---

# Project 01 — Blink

*Easy communication through Wi-Fi*

## Overview

This project is about creating a small wireless device that lets two people send quick, predefined messages without needing a phone.

I wanted to build Blink because in places like classrooms or study halls, phones can be distracting or not allowed, yet you still want a quiet way to check in with a friend.

Using two ESP32 boards connected over Wi-Fi / ESP-NOW, the device lets you scroll through short preset messages using physical buttons and send one with a single click. When a message arrives, an LED flashes and the message appears right on the screen.


## System Flowchart

<img src="./flowchart.jpeg" alt="Blink System Flowchart" width="450">

## Materials & Design

### Components Used
* **Microcontroller:** 2x ESP32 development boards (for built-in Wi-Fi and ESP-NOW wireless communication)
* **Display:** 2x OLED screens (0.96-inch I2C) to show the message menu and incoming texts
* **Inputs:** Push buttons (Up, Down, Send, and Acknowledge)
* **Alert Indicator:** Status LEDs (plus current-limiting resistors) to blink when a new message arrives
* **Power & Wiring:** Breadboards, jumper wires, and USB cables or LiPo battery packs for portable power
* **Enclosure:** Compact pocket-sized casing (3D-printed or laser-cut) with cutouts for the screen, buttons, and LED

### Design Choices

* **Direct Wireless Connection (ESP-NOW):** Instead of relying on an internet router or mobile app,Blink uses ESP-NOW so the two devices communicate directly with low latency and minimal       power.
* **Tactile Button Interface:** Physical buttons let you scroll through preset messages and send them by feel, keeping the device simple and distraction-free.
* **Silent Visual Alerts:** A flashing LED paired with a high-contrast OLED screen makes incoming messages easy to notice quietly without sounds or buzzing.


  
