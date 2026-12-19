# Week 2 – Hardware Setup & I²S Audio Interface

[← Project 5 Main Page](../README.md)

## 1. Introduction

Briefly introduce the audio acquisition and playback functions developed this week.

During Week 2, our team focused on hardware assembly and initial I²S software setup on the Raspberry Pi Pico in Visual Studio Code with PlatformIO. We soldered and wired the INMP441 MEMS microphone and MAX98357A Class-D I²S amplifier onto the board, and began developing the C++ audio capture and playback firmware. However, we were unable to get full real-time audio transfer working this week due to missing and incompatible I²S library configurations in our PlatformIO environment.

## 2. Design Summary

Explain the microphone and DAC/amplifier connections, I²S pin assignments and configuration, and how audio samples move from input to output. Include a wiring diagram or link and identify important software functions or libraries. Avoid repeating the overall system architecture from the main page.

* **Hardware Connections & I²S Pin Assignments:**
  * **INMP441 Microphone (Input):** Wired to `3.3V` and `GND` (with `L/R` tied to `GND` for Left channel), `SD` (Data In) → `GP22`, `SCK` (BCLK) → `GP27`, and `WS` (LRCLK) → `GP28`.
  * **MAX98357A Amplifier (Output):** Wired to `5V` (`VBUS`) and `GND`, `DIN` (Data Out) → `GP15`, `BCLK` → `GP13`, `LRC` (WS) → `GP14`, and the speaker terminals connected to `SPK+` and `SPK−` ([Wiring Diagram](docs/wiring_diagram.png)).
* **Software Configuration & Intended Sample Flow:**
  * Initialized separate I²S input (`i2sIn`) and output (`i2sOut`) interfaces targeting a **16 kHz** sampling rate (`SAMPLE_RATE = 16000`) with DMA buffering (`setBuffers(8, 256)`).
  * In the intended pass-through pipeline, raw 32-bit microphone samples are read from `GP22`, scaled to 16-bit signed integers, and written out via `GP15` to drive the MAX98357A amplifier ([Source Code](src/main.cpp)).

## 3. Testing and Results

Describe tests of microphone input, audio output, and microphone-to-speaker playback. State what you heard or measured and whether audio transfer worked as expected. Link to recordings, screenshots, measurements, or demonstration videos.

* **Hardware & Continuity Verification:** Verified all soldered header pins, power rails (`3.3V` to INMP441, `5V` to MAX98357A), and GPIO connections on the breadboard/protoboard; the Raspberry Pi Pico powered on and flashed firmware via PlatformIO without hardware shorts.
* **Audio Input, Output & Pass-Through Tests:** Attempted to compile and run initial I²S microphone read and speaker output tests. Because the required PIO/I²S library headers and board framework definitions were missing or mismatched, audio data transfer did not execute and no sound was produced at the speaker during Week 2.
* **Evidence:** [Insert link to board hardware photo, PlatformIO build error screenshot, or GitHub commit]

## 4. Challenges and Solutions

Describe any audio interface issues (such as no sound, distortion, or configuration errors), how they were addressed, and what remains unresolved.

* **Missing & Incompatible I²S Libraries:** The default PlatformIO board setup lacked the proper `arduino-pico` `<I2S.h>` library and matching PIO assembly headers (`i2s_microphone.pio.h`), resulting in compilation errors and no audio output. *Attempted Solution:* Tested alternative I²S library configurations and custom PIO clock/data pin mappings (`GP22`/`GP27` and `GP15`/`GP13`) to isolate the framework mismatch.
* **Unresolved Items:** Resolving the `arduino-pico` I²S library dependency in `platformio.ini` and verifying working 16 kHz microphone-to-speaker audio transfer remain open for Week 3.

## 5. Individual Contributions

For each group member, state the specific tasks completed and provide a link or other evidence of their contribution. Use short bullet points; no table is required.

* **[Member 1 – You]:** Set up the PlatformIO project structure, configured GPIO pin definitions, and wrote the initial I²S input/output firmware in `main.cpp` ([Commit Link]).
* **[Member 2 – Partner]:** Soldered header pins onto the Raspberry Pi Pico, INMP441 microphone, and MAX98357A amplifier, and wired/tested the hardware connections on the board 

## 6. Next Steps

Identify the next steps for sampling settings and basic digital filtering in Week 3.

* **Fix I²S Library Configuration:** Update `platformio.ini` to use the compatible `arduino-pico` core with `<I2S.h>` and verify clean compilation and 16 kHz clock generation (`SAMPLE_RATE = 16000`).
* **Verify Live Audio Pass-Through:** Confirm working microphone capture (`GP22`/`GP27`) and speaker playback (`GP15`/`GP13`) before adding signal conditioning.
* **Begin Basic Digital Filtering:** Implement DC offset removal and initial high-pass/low-pass filtering on incoming 16 kHz samples in Week 3.
