# Week 4 – Application Development

[← Project 5 Main Page](../README.md)

## 1. Introduction

Briefly introduce the application functions developed this week and the progress achieved.

During Week 4, our team implemented and verified real-time digital signal conditioning and a tremolo audio effect on the Raspberry Pi Pico in C++ (PlatformIO). Building on our 16 kHz I2S audio pipeline (`SAMPLE_RATE = 16000`), we added DC offset removal, cascaded high-pass and low-pass filters, a sine-wave Low-Frequency Oscillator (LFO) amplitude modulator (`TREMOLO_RATE_HZ = 2.5f`, `TREMOLO_DEPTH = 0.65f`), and a peak limiter (`MAX_LIMIT = 12000`), verifying the full DSP chain with both test audio (`test_audio.h`) and live microphone-to-speaker playback.

## 2. Design Summary

Explain the application-specific audio processing algorithm and its main settings. Describe how audio input, processing, and playback are integrated, including buffering or block processing where applicable. Link to key source files and relevant diagrams.

Audio streaming is handled sample-by-sample inside `loop()`, paced automatically at **16 kHz** (`SAMPLE_RATE`) by blocking writes to the 8×256 DMA TX buffer (`i2sOut.setBuffers(8, 256)` and `i2sOut.write16(cleanSample, cleanSample)`), while Core 1 (`setup1()`/`loop1()`) blinks `LED_PIN` (`GP25`) as a non-blocking heartbeat:

* **Signal Conditioning:** Incoming samples (from `i2sIn` on `GP22`/`GP27` or flash array `TEST_AUDIO` in `test_audio.h`) pass through an exponential moving-average DC offset remover (`dcOffset`, shift `>> 8`), a single-pole high-pass filter (`lpLow`, shift `>> 6`) to cut low rumble, and a low-pass filter (`lpOut`, shift `>> 2`) to smooth high-frequency noise.
* **Tremolo Algorithm:** A phase accumulator (`lfoPhase`, incremented by `PHASE_INC`) generates a unipolar sine wave (`lfoNorm`) at `TREMOLO_RATE_HZ = 2.5f` with `TREMOLO_DEPTH = 0.65f`. The resulting gain is scaled to fixed-point (`tremoloGain256`, `0..256`) and applied via `(scaled * tremoloGain256) >> 8`.
* **Peak Limiting & Output:** Processed samples are clamped within `±MAX_LIMIT` (`12000`) to prevent MAX98357A amplifier clipping before stereo output on `GP13`/`GP15` ([Source Code](src/main.cpp) | [Test Audio Header](include/test_audio.h)).

## 3. Testing and Results

Describe tests of the application's main features and real-time operation. Explain what worked, what did not, and how you verified the audio effect. Link to recordings, measurements, screenshots, or short demonstrations.

* **Deterministic DSP Verification (`TEST_AUDIO`):** Using pre-recorded 16-bit audio from `test_audio.h`, we verified that `dcOffset`, `lpLow`, and `lpOut` removed baseline drift and high-frequency hiss without distorting speech or melody.
* **Tremolo Effect Verification:** Tested `TREMOLO_RATE_HZ = 2.5f` and `TREMOLO_DEPTH = 0.65f` through the speaker; the output produced a smooth, rhythmic 2.5 Hz amplitude sweep with zero audible clicks or buffer dropouts.
* **Live Real-Time Operation:** Re-enabled `i2sIn` (`GP22`/`GP27`) for live microphone-to-speaker pass-through; the Pico processed the filter chain and tremolo continuously in real time while maintaining steady `LED_PIN` blinks on Core 1.
* **Evidence:** [Insert link to demo video, audio recordings, or screenshots]

## 4. Challenges and Solutions

Describe challenges, solutions attempted, and remaining issues.

* **Acoustic Feedback During Effect Tuning:** Testing the tremolo with the INMP441 microphone and speaker active simultaneously caused feedback squealing that masked the LFO modulation. *Solution:* Temporarily commented out `i2sIn` and routed `TEST_AUDIO` from `test_audio.h` through the DSP loop to tune filter shifts and tremolo depth cleanly before restoring live mic input.
* **Signal Clipping on Loud Transients:** Combining gain modulation with varying input levels occasionally overdrove the MAX98357A amplifier. *Solution:* Added DC centering (`dcOffset`) and raised/tuned the digital peak limiter (`MAX_LIMIT = 12000`) right before `i2sOut.write16()`.
* **Remaining Issues:** None; the real-time DSP pipeline runs stably at 16 kHz and is ready for final demonstration.

## 5. Individual Contributions

For each group member, state the specific tasks completed and provide a link or other evidence of their contribution. Use short bullet points; no table is required.

* **[Member 1]:** Implemented the DC offset removal (`dcOffset`), high-pass (`lpLow`), and low-pass (`lpOut`) digital filters, and generated `test_audio.h` for isolated DSP testing ([Commit Link]).
* **[Member 2]:** Built the sine LFO tremolo modulation (`lfoPhase`, `TREMOLO_RATE_HZ`, `TREMOLO_DEPTH`) and peak limiter (`MAX_LIMIT`), verified live playback, and captured test recordings ([Commit / Media Link]).

## 6. Next Steps

Identify tasks to complete before the final system demonstration, including final testing, code cleanup, video, and supporting documentation.

* **Final Code Cleanup:** Remove commented-out debug blocks in `main.cpp`, ensure live `i2sIn` microphone input is active by default, and finalize inline comments across `main.cpp` and `test_audio.h`.
* **End-to-End Final Testing:** Run a full hardware check of the Raspberry Pi Pico, INMP441 mic, and MAX98357A amplifier at 16 kHz to verify clean audio quality and stable tremolo depth.
* **Demo Video & Documentation:** Record the final system demonstration video showing live voice input with the tremolo effect active, update the repository README/wiring diagram, and submit all final deliverables.
