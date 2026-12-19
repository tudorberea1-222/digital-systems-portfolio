# Week 2 – Audio Interface Development


## 1. Introduction

Briefly introduce the audio acquisition and playback functions developed this week.

During week 2, our team developed and verified real-time digital audio acquisition and playback on the Raspberry Pi Pico using C++ in Visual Studio Code with PlatformIO. We interfaced an I2S MEMS microphone for audio capture and a MAX98357A Class-D I2S amplifier with a speaker for audio output, achieving continuous live microphone-to-speaker audio pass through at a 16 kHz sampling rate ahead of implementing our tremolo effect.

## 2. Design Summary

Using the arduino-pico I2S library, we configured I2sIn(INPUT) (32-bit) and i2sOut(OUTPUT) (16-bit) at SAMPLE_RATE (16 kHz) with DMA buffers via setDATA(), setBCLK(), setBitsPerSample(), setBuffers(8, 256), and begin(SAMPLE_RATE):
• Connections: The INMP441 mic wires to 3.3V/GND, SCK→GP27 (MIC_BCLK_PIN), WS→GP28, and SD→GP22 (MIC_SD_PIN). The MAX98357A amp wires to 5V/GND, BCLK→GP13 (SPK_BCLK_PIN), LRC→GP14, DIN→GP15 (SPK_DOUT_PIN), and the speaker on SPK+/SPK− 
• Sample Flow: Samples are captured from the mic input (and verified using TEST_AUDIO[] from test_audio.h), passed through DC offset removal, high-pass/low-pass filters, and a peak limiter (MAX_LIMIT), and streamed stereo to the speaker via i2sOut.write16(cleanSample, cleanSample) 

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
