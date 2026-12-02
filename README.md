
# Neuro8Q
<img width="1097" height="652" alt="Neuro8Q-screenshot" src="https://github.com/user-attachments/assets/01aad531-7d54-4866-aac5-b6f357495a6c" />
A personal 8-band parametric equalizer (VST3, Windows 64-bit) with an interactive curve and spectrum analyzer. Part of the Neuro plugin suite: a transparent signal path for mixing and mastering. Free, non-commercial.

## Features
- **8 bands** with an interactive curve and spectrum analyzer (Off / Pre / Post)
- **Band types:** Bell, Low Shelf, High Shelf, High Pass, Low Pass (6/12/24/48 dB/oct), Notch, Tilt Shelf
- **Zero Latency mode:** minimum-phase filters, no latency. Optional 1x / 2x / 4x oversampling keeps the top end from bunching up near Nyquist, so a bell at 16-19 kHz behaves like an analog one. The curve on screen shows the real response including oversampling.
- **Linear Phase mode:** FIR built from the same curve. Latency is reported to the host (about 43 ms at the Low setting, 85 ms at Medium, 171 ms at High, at 48 kHz).
- Output gain up to +6 dB with a level meter

## Controls
- Double-click an empty spot on the graph to add a band. The type depends on where you click: Low Cut below 80 Hz, Low Shelf 80-160 Hz, Bell 160 Hz-5 kHz, High Shelf 5-8 kHz, High Cut above 8 kHz.
- Hover a point to get Freq / Gain / Q knobs and the filter type. Drag to change frequency and gain (Shift for fine control), mouse wheel changes Q.
- Delete a band with the x button, right-click, or the Delete key.
- Double-click a knob to reset it, click a number to type a value.

## Download
Get the latest build from the [Releases](../../releases) page. Unzip it and copy `Neuro8Q.vst3` to `C:\Program Files\Common Files\VST3\` (administrator rights needed), then rescan plugins in your DAW.

## Status
- Windows 64-bit, VST3
- Native AAX for Pro Tools is planned (needs Avid developer signing)
- Early release (v0.1.0): feedback is welcome in [Issues](../../issues)

## License
Free to use, no warranty. See `LICENSE.txt` in the download. Built with JUCE and the VST3 SDK.

More plugins: [neurosound9](https://github.com/neurosound9)
