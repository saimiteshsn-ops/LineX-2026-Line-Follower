# LineX-2026-Line-Follower
# LineX 2026 – Autonomous Line-Following Robot

## Hardware
- Arduino Nano on a Techgeeks Blueprint 01 board
- TB6612FNG dual motor driver
- Two [motor type and RPM] DC motors with [chassis/wheel details]
- [Battery type and voltage]
- Two push buttons and two status LEDs

## Sensors
ARC-16 16-channel IR sensor array, read through a multiplexer. Readings are
normalised using calibration values stored in EEPROM, and a weighted average
gives the position of the line.

## Navigation Logic
A PD controller running on a 500 Hz loop adjusts the two motor speeds according
to the line position error, slowing down as the error grows. The firmware also
includes logic for gaps, T and Y junctions, loops, inverted (white line)
sections, lost-line recovery and end-tile detection.

## How to Run
1. Upload `LFR_3_Race/LFR_3_Race.ino` using the Arduino IDE (board: Arduino Nano).
2. Place the robot centred on the line and press the left button to calibrate.
3. Press the right button for the safe profile, or hold it for over 1 s for race.
