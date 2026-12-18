# Week 2 – Audio Interface Development


## 1. Introduction

Briefly introduce the audio acquisition and playback functions developed this week.

During week 2, our team developed and verified real-time digital audio acquisition and playback on the Raspberry Pi Pico using C++ in Visual Studio Code with PlatformIO. We interfaced an I2S MEMS microphone for audio capture and a MAX98357A Class-D I2S amplifier with a speaker for audio output, achieving continuous live microphone-to-speaker audio pass through at a 16 kHz sampling rate ahead of implementing our tremolo effect.

## 2. Design Summary

The system uses the arduino-pico framework's PIO-based I2S library to manage audio peripherals independently of the main

## 3. Testing and Results

Describe tests of microphone input, audio output, and microphone-to-speaker playback. State what you heard or measured and whether audio transfer worked as expected. Link to recordings, screenshots, measurements, or demonstration videos.

[Describe your tests, actual results, and evidence here.]

## 4. Challenges and Solutions

Describe any audio interface issues (such as no sound, distortion, or configuration errors), how they were addressed, and what remains unresolved.

[Briefly describe challenges and how they were handled.]

## 5. Individual Contributions

For each group member, state the specific tasks completed and provide a link or other evidence of their contribution. Use short bullet points; no table is required.

- **[Member 1]:** [Tasks and evidence]
- **[Member 2]:** [Tasks and evidence]
- **[Member 3]:** [Tasks and evidence]

## 6. Next Steps

Identify the next steps for sampling settings and basic digital filtering in Week 3.

[Briefly list the next tasks.]
