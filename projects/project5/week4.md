# Week 4 – Application Development

[← Project 5 Main Page](../README.md)

## 1. Introduction

Briefly introduce the application functions developed this week and the progress achieved.

During Week 4, our team implemented and verified the real-time digital signal processing (DSP) and tremolo audio effect pipeline on the Raspberry Pi Pico in C++ (PlatformIO). Building on our 16 kHz I2S audio interface (`SAMPLE_RATE = 16000`), we built a Python script to convert a 16-bit PCM WAV file (`test_500hz.wav`) into a 5-second (`80000`-sample) C header (`src/test_audio.h`) for deterministic testing, and implemented DC offset removal, cascaded high-pass and low-pass filters, a sine-wave Low-Frequency Oscillator (LFO) tremolo modulator (`TREMOLO_RATE_HZ = 2.5f`, `TREMOLO_DEPTH = 0.65f`), and a peak limiter (`MAX_LIMIT = 12000`) in `main.cpp`.

## 2. Design Summary


Audio samples are processed sample-by-sample inside `loop()` and paced automatically at **16 kHz** (`SAMPLE_RATE`) via blocking stereo writes to the 8×256 DMA TX buffer (`i2sOut.setBuffers(8, 256)` and `i2sOut.write16(cleanSample, cleanSample)` on `SPK_DOUT_PIN = 15` and `SPK_BCLK_PIN = 13`), while Core 1 (`setup1()`/`loop1()`) toggles `LED_PIN` (`GP25`) every 500 ms as a non-blocking heartbeat:

* **Test Vector Generation & Input Integration:** A Python utility reads `test_500hz.wav`, downmixes multi-channel audio to mono, resamples it to `16000` Hz, and exports the `int16_t TEST_AUDIO[]` array (`TEST_AUDIO_LEN = 80000`) to `src/test_audio.h`. In `main.cpp`, `loop()` reads seamlessly from `TEST_AUDIO[]` (with `i2sIn` on `MIC_SD_PIN = 22` / `MIC_BCLK_PIN = 27` and the `i2s_microphone` PIO program available for live mic capture).
* **Digital Filter Conditioning:** Each sample passes through an exponential moving-average DC offset remover (`dcOffset += (rawSample - dcOffset) >> 8`), a single-pole high-pass filter (`lpLow += (centered - lpLow) >> 6`) to attenuate low-frequency rumble, and a low-pass smoothing filter (`lpOut += (highPassed - lpOut) >> 2`).
* **Tremolo LFO & Peak Limiter:** A phase accumulator (`lfoPhase`, incremented by `PHASE_INC`) computes a unipolar sine wave (`lfoNorm = 0.5f * (1.0f + sinf(lfoPhase))`) at `TREMOLO_RATE_HZ = 2.5f` and `TREMOLO_DEPTH = 0.65f`, converting the gain into fixed-point (`tremoloGain256`, `0..256`) applied via `(scaled * tremoloGain256) >> 8`. Processed samples are clamped within `±MAX_LIMIT` (`12000`) before output ([main.cpp](src/main.cpp) | [test_audio.h](src/test_audio.h) | [WAV Converter Script](wav_to_header.py) | [i2s_microphone PIO Header](include/i2s_microphone.pio.h)).

## 3. Testing and Results


* **Deterministic DSP & Filter Verification:** Using the 5-second 500 Hz test tone (`TEST_AUDIO` in `src/test_audio.h`), we verified that `dcOffset`, `lpLow`, and `lpOut` preserved the 500 Hz fundamental cleanly without baseline drift or aliasing.
* **Tremolo Effect Verification:** Tested `TREMOLO_RATE_HZ = 2.5f` and `TREMOLO_DEPTH = 0.65f` through the MAX98357A amplifier and speaker; the output produced a smooth, rhythmic 2.5 Hz amplitude sweep with zero audible clicks or DMA buffer underruns.
* **Real-Time Pacing & Dual-Core Operation:** Confirmed steady 16 kHz audio streaming paced by `i2sOut.write16(cleanSample, cleanSample)` on Core 0 alongside uninterrupted 1 Hz status LED blinking (`LED_PIN = 25`) on Core 1.
* **Evidence:** [Insert links to demo video, audio recordings, or oscilloscope/plotter screenshots]

## 4. Challenges and Solutions

Describe challenges, solutions attempted, and remaining issues.

* **Acoustic Feedback Masking Effect Tuning:** Testing the tremolo with the live INMP441 microphone (`i2sIn`) and speaker active simultaneously caused feedback squealing that made it difficult to judge `TREMOLO_RATE_HZ` and `TREMOLO_DEPTH`. *Solution:* Built a Python script to convert a clean 500 Hz WAV file into `src/test_audio.h` (`TEST_AUDIO[]`) and temporarily commented out `i2sIn` in `main.cpp` so we could isolate and verify the filter shifts and tremolo modulation deterministically.
* **Bit-Depth & Limiter Threshold Adjustment:** Switching from 32-bit raw microphone reads to 16-bit full-scale `TEST_AUDIO[]` samples meant the `>> 16` right-shift was no longer needed and the original `2500` peak limiter threshold clipped the sine wave. *Solution:* Removed the `>> 16` shift for 16-bit input and raised `MAX_LIMIT` to `12000` to prevent MAX98357A clipping while maintaining headroom.


## 5. Individual Contributions

For each group member, state the specific tasks completed and provide a link or other evidence of their contribution. Use short bullet points; no table is required.

* **[Matieu]:** Fixed the code from week 2 to actually have the tremolo effect up and running
* **[Tudor]:** Assisted with troubleshooting code and staying up to date on the needs of the projet

## 6. Next Steps

Identify tasks to complete before the final system demonstration, including final testing, code cleanup, video, and supporting documentation.

* **Switch Back to Live Microphone Input & Code Cleanup:** Uncomment `i2sIn` (`MIC_SD_PIN = 22`, `MIC_BCLK_PIN = 27`) in `main.cpp`, restore the 32-bit-to-16-bit input scaling (`>> 16`) for live INMP441 capture, and remove temporary `TEST_AUDIO` debug blocks.
* **Final Hardware & Real-Time Testing:** Run an end-to-end test with the live microphone, Raspberry Pi Pico, and MAX98357A speaker to verify clean voice pass-through with the 2.5 Hz tremolo effect active.
* **Demo Video & Supporting Documentation:** Record the final demonstration video, update the repository README and wiring diagram, and submit all final project deliverables.
