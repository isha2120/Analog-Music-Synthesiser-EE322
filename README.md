# Analog-Music-Synthesiser-EE322
🗃️ Design of Analog Music Synthesiser<br>
📌 EE 322 Analog &amp; Mixed Signal Circuits | Prof. Madhav Pathak, IIT Gandhinagar<br>
🗓️ Sep’25 – Nov’25

Designed and implemented a PCB-based polyphonic analog music synthesiser to generate the C major scale, using 8 op-amp astable multivibrator oscillators with RC timing networks setting each oscillator to a distinct note, triggered independently through push-button note selection.

**What you will find here:** how the synthesiser works, the oscillator design equation, the breadboard prototype with oscilloscope measurements and videos, and the KiCad PCB and TINA-TI design files.

| To see | Go to |
|---|---|
| The synthesiser playing notes (with sound) | [`media/breadboard_playing_notes.mp4`](media/breadboard_playing_notes.mp4) |
| The C4 oscillator on the oscilloscope | [`media/breadboard_scope_C4.mp4`](media/breadboard_scope_C4.mp4) |
| The PCB layout | [`hardware/kicad/`](hardware/kicad) (open `ProjectAnalog.kicad_pro` in KiCad) |
| The circuit simulations | [`hardware/tina-ti/`](hardware/tina-ti) (open in TINA-TI) |

## How It Works

<p align="center"><img src="images/block_diagram.png" width="720" alt="Block diagram: push-button oscillators, op-amp adder, audio amplifier, speaker"></p>

1. **Signal generator.** Eight op-amp astable multivibrators, one per note of the C major scale from C4 to C5, each produce a square wave. A push button in each oscillator's timing path turns its note on.
2. **Adder.** An op-amp summing amplifier (TL072) adds the outputs of all active oscillators, so several keys can be pressed together (polyphony).
3. **Audio amplifier.** A power amplifier stage (TDA2030) amplifies the summed waveform and drives the loudspeaker.

## Oscillator Design

<p align="center"><img src="images/astable_oscillator.png" width="420" alt="Op-amp astable multivibrator with push-button switch in the timing path"></p>

The op amp acts as a comparator with positive feedback through R<sub>1</sub> and R<sub>2</sub>, while C charges and discharges through R. The period, and so the note, is set by [1]

$$f_0 = \frac{1}{2RC\,\ln\left(1 + 2R_1/R_2\right)}$$

All eight oscillators use C = 220 nF, R<sub>1</sub> = 5.6 kΩ and R<sub>2</sub> = 100 kΩ, so only the timing resistance R changes from note to note. Note frequencies follow the standard octave-4 values [2]. For C4 (261.63 Hz), R = 82 kΩ gives f<sub>0</sub> ≈ 261 Hz.

## Breadboard Prototype

The full circuit was first built and tested on a breadboard before moving to the PCB.

<p align="center">
<img src="images/breadboard_prototype.jpg" width="440" alt="Breadboard prototype with push buttons and speaker">
<img src="images/breadboard_scope_C4.jpg" width="440" alt="Oscilloscope showing the C4 square wave">
</p>

- The C4 oscillator output measured **267.9 Hz** with a **22.0 V** peak-to-peak square wave on a Tektronix TBS1072C oscilloscope, within about 2.4 % of the 261.63 Hz target.
- Pressing the push buttons played each note, and several notes together, through the speaker. See [`media/breadboard_playing_notes.mp4`](media/breadboard_playing_notes.mp4).

## PCB

<p align="center"><img src="images/pcb_layout.png" width="720" alt="Two-layer PCB layout: front copper in red, back copper in blue"></p>

- **2-layer board** designed in KiCad (front copper in red, back copper in blue in the render above).
- **72 components**, all through-hole: four TL084 quad op amps for the oscillators and buffers, a TL072 adder, a TDA2030 audio amplifier, 48 resistors, eight 220 nF timing capacitors and eight push buttons (SW1–SW8, one per note).
- Power enters through a 3-pin header (±8 V and GND) and the speaker connects to a 2-pin header.

The render above is generated from `hardware/kicad/ProjectAnalog.kicad_pcb`.

## Repository Layout

```
images/            figures used in this README
media/             breadboard videos (oscilloscope, playing notes with sound)
hardware/kicad/    KiCad project and PCB layout
hardware/tina-ti/  TINA-TI circuit simulation files
```

## References

[1] S. Franco, *Design with Operational Amplifiers and Analog Integrated Circuits*, 4th ed. New York, NY, USA: McGraw-Hill Education, 2015.

[2] MixButton, "Music note to frequency chart." [Online]. Available: https://mixbutton.com/music-tools/frequency-and-pitch/music-note-to-frequency-chart
