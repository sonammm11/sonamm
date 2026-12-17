# Project 03 — Habit Tap Board

## Why I Want to Build This
I have tried plenty of habit-tracking apps on my phone, and honestly, I usually stop opening them after a week once they get buried behind notifications. I wanted something physical sitting on my wall or desk that I can actually press—something hard to ignore.

The **Habit Tap Board** is a simple wooden board with five tactile buttons and backlit acrylic icons for my daily habits (Water, Study, Walk, Read, and Sleep). Whenever I finish one, I just tap the button and the icon lights up for the rest of the day. It gives me a quick visual check of my progress without having to pick up my phone.

## How It Works
* **Inputs:** 5 × tactile push buttons wired with `INPUT_PULLUP` to `GND`
* **Brain:** ESP32 DevKit (planning to move this to a custom PCB later on)
* **Outputs:** 5 × WS2812B (NeoPixel) LEDs placed behind engraved acrylic tiles, plus a small piezo buzzer if I want a quick beep on press
* **Power:** 5V via USB-C (I might add a 3.7V LiPo battery later so it can hang anywhere without a cable)

## Draft Pinout

| Component | Component Pin | ESP32 Pin | What It Does |
| :--- | :--- | :--- | :--- |
| **Habit 1 (Water)** | Signal / Ground | `GPIO 13` / `GND` | Marks Water as done |
| **Habit 2 (Study)** | Signal / Ground | `GPIO 12` / `GND` | Marks Study as done |
| **Habit 3 (Walk)** | Signal / Ground | `GPIO 14` / `GND` | Marks Walk as done |
| **Habit 4 (Read)** | Signal / Ground | `GPIO 27` / `GND` | Marks Read as done |
| **Habit 5 (Sleep)** | Signal / Ground | `GPIO 26` / `GND` | Marks Sleep as done |
| **LED Strip (5 LEDs)** | `DIN` / `VCC` / `GND` | `GPIO 25` / `5V` / `GND` | Lights up the icon when pressed |
| **Piezo Buzzer** *(optional)* | `+` / `-` | `GPIO 33` / `GND` | Short confirmation beep |

## How I Plan to Make It
* **Laser Cutting / CNC:** A plywood frame for the main body and frosted acrylic tiles with the habit icons engraved on them.
* **3D Printing:** Custom caps for the buttons, small inner dividers so light from one LED doesn't bleed into the next icon, and brackets for mounting it on the wall.
* **Electronics:** A custom milled PCB to keep the wiring neat and connect the microcontroller, buttons, and LEDs directly.

## Rough Bill of Materials (BOM)

| Part | Qty | Notes |
| :--- | :---: | :--- |
| ESP32 DevKit / Custom PCB | 1 | Main board to handle inputs and daily reset |
| Tactile Push Buttons | 5 | One for each daily habit |
| WS2812B (NeoPixel) LEDs | 5 | Backlights behind the engraved tiles |
| Plywood Sheet (3–6 mm) | 1 | Outer housing and back cover |
| Frosted / Clear Acrylic (3 mm) | 1 | Engraved habit icons |
| PLA Filament | — | Button caps and internal light baffles |
| USB-C Cable | 1 | For 5V power |

## Next Steps
1. Sketch out the board layout and figure out the spacing between icons.
2. Model the frame, button caps, and light dividers in Tinkercad / Fusion 360.
3. Put together the circuit wiring in Cirkit Designer.
4. Write the code to toggle the LEDs on press and clear them at midnight.
