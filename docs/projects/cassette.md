# Project 02 — 3D-Printed Cassette MP3 Player

*A digital music player inspired by the design of old cassette tapes.*

## 1. Overview

For this project, I want to make a portable music player that looks like an old cassette tape but uses modern digital technology.

The idea is to take the familiar design of a cassette and turn it into something that can actually play music. Instead of using a magnetic tape, I plan to use an ESP32-S3 to control the music playback. All the electronics will be placed inside a custom 3D-printed cassette-shaped case.

I also want to add a small display on the front with two animated cassette reels. The reels will rotate when music is playing, just like the reels inside a real cassette tape.

My aim is to combine electronics, programming and 3D printing to create a small music player that is both useful and interesting to use.

## 2. Inspiration & Concept Development

I got the idea from traditional cassette tapes and portable music players.

I find the design of old cassette tapes quite interesting, especially the two reels, transparent window and physical buttons. Even though people mostly use digital music players now, cassette tapes have a very recognisable look.

I wanted to take that old design and turn it into something more modern.

Instead of making a cassette-shaped object just for decoration, I want to make it functional. It should be able to play digital music while still keeping the appearance of a traditional cassette.

![Sony cassette inspiration](cassette_inspo.jpg)

*Figure 1. Sony cassette tape used as a visual reference for my project.*


### Design Goals

- Make a functional music player inspired by an old cassette tape.
- Keep the design small and portable.
- Add animated reels to make it look like a real cassette.
- Use physical buttons for controlling the music.
- Fit all the electronics inside a custom 3D-printed case.
- Keep the overall design simple and easy to use.

## 3. Proposed Features & Functionality

I have a few features in mind for this project. The main focus is to make the device work as a music player while keeping some of the familiar features of an old cassette.

### Digital Music Playback

The player will use an ESP32-S3 to manage music playback. I plan to store the music files on a microSD card so that the device can play music without needing an internet connection.

### Animated Cassette Reels

I want to include a small display on the front of the device to show two cassette reels.

The reels will rotate when music is playing and stop when it is paused. This will recreate the movement of a traditional cassette, even though the music is stored digitally.

### Physical Playback Controls

I plan to use physical buttons so that the player can be controlled directly without needing a phone.

The proposed controls are:

- Play / Pause
- Next Track
- Previous Track
- Volume Up
- Volume Down

### Portable Design

The device should be small enough to carry around easily. I plan to use a rechargeable battery so that it does not always need to be connected to a power source.

### Audio Output

The music will be played through a suitable speaker or headphone connection. I will decide on the final option after checking the available components and the space inside the case.

## 4. System Architecture

The ESP32-S3 will be the main controller of the project. It will connect and manage the different components, including the display, microSD card, audio amplifier and buttons.

The basic working process will be:

1. Music files will be saved on a microSD card.
2. The ESP32-S3 will read the selected music file.
3. The audio data will be sent to an audio amplifier.
4. The amplifier will produce the audio output.
5. The display will show the cassette reel animation while the music is playing.
6. The buttons will allow the user to control the music.

All the components will work together to make the cassette-shaped device function as a digital music player.

## 5. Materials & Components

For this project, I will need a few electronic components and materials for making the outer case.

### Proposed Electronic Components

| Component | Purpose |
|---|---|
| ESP32-S3 | Main microcontroller |
| MicroSD card module | Stores music files |
| Small OLED or TFT display | Shows the animated cassette reels |
| I2S audio amplifier | Handles audio output |
| Speaker or headphone output | Plays the music |
| Push buttons | Controls music playback |
| Rechargeable battery | Powers the device |
| Charging and protection module | Handles battery charging and protection |
| Connecting wires and PCB | Connects the components |

*These are the components I am considering at the moment. The final selection will depend on availability and compatibility.*

### Proposed Fabrication Materials

- PLA filament for the main cassette body.
- Transparent or translucent acrylic for some of the details.
- Small screws and fasteners for assembly.
- Additional supports for holding the electronics inside the case.

## 6. Electronics & Circuit Design

The ESP32-S3 will be at the centre of the electronic system.

It will read the music files from the microSD card and send the audio data to the amplifier through a digital audio connection.

The display will also be connected to the ESP32-S3. This will allow it to show the animated reels and other playback information.

I will use physical buttons to give commands to the microcontroller. Each button will have its own function, such as playing music, changing tracks or adjusting the volume.

Before fitting everything inside the cassette case, I will first connect the components and test them separately. This will help me find any problems before moving on to the final assembly.

## 7. Programming & Audio Playback

For the programming part, I will need to make sure that all the components work together properly.

Some of the main things I plan to work on are:

- Setting up the ESP32-S3.
- Reading music files from the microSD card.
- Making the music play and pause.
- Detecting button presses.
- Changing tracks and adjusting the volume.
- Showing playback information on the display.
- Creating the animated cassette reels.

One feature I particularly want to get working is the reel animation. I want the reels to rotate when the music is playing and stop when it is paused.

I will keep the controls simple so that the player is easy to understand and use.

## 8. Fabrication & Assembly Plan

The outer case will be designed to look like a traditional cassette tape. However, it will also need enough space inside to fit all the electronic components.

My planned fabrication process is:

1. Decide on the overall shape and appearance of the cassette.
2. Plan where the display, buttons and other components will go.
3. Figure out how much internal space is needed for the electronics.
4. Prepare the case for 3D printing.
5. Print the main body using PLA filament.
6. Make the necessary openings for the display, buttons and charging port.
7. Place the electronic components inside the case.
8. Connect everything and test the device.
9. Complete the final assembly.

I want the outside to look simple and clean while keeping all the important controls accessible.

## 9. Testing & Troubleshooting Plan

I will test each part of the device before putting everything together. This will make it easier to identify problems and fix them during development.

### Audio Playback

- Check if the microSD card can be read properly.
- Test whether the music files play.
- Check the audio output.
- Test the track and volume controls.

### Display

- Check if the display works.
- Test the cassette reel animation.
- Make sure the reels move during playback and stop when paused.

### Physical Controls

- Check if all the buttons respond properly.
- Make sure each button performs the correct function.

### Power

- Test the rechargeable battery.
- Check if the charging system works.
- Check how long the device can run on battery power.

### Final Integration

- Make sure all the components fit inside the case.
- Check that the buttons, display and audio output work together.
- Test the complete device as a portable music player.

## 10. Expected Final Outcome

The final outcome I am aiming for is a small digital music player that looks like a traditional cassette tape.

It will have music playback, physical buttons and a small display showing animated cassette reels. All the electronics will be fitted inside a custom 3D-printed case.

I want to create something that takes the design of an old everyday object and gives it a new purpose using modern technology. The finished product should be functional while still keeping the nostalgic look of a cassette player.

## 11. Learning Objectives

Through this project, I want to learn more about:

- Using and programming the ESP32-S3.
- How digital audio playback works.
- Connecting displays and other electronic components.
- Programming animations and visual feedback.
- Designing cases for electronic devices.
- Using 3D printing to make functional objects.
- Connecting hardware and software to create a working product.

## 12. Project Status

**Current Stage:** Concept Development & Electronics Planning

At this stage, I have the main idea and a list of features I would like to include in the project. I have also started thinking about the electronic components that will be needed.

My next step is to research the components, check their compatibility and figure out how everything will be connected.

Some parts of the design may change as I start testing and developing the project. I will make adjustments depending on what works best and what materials and components are available.
