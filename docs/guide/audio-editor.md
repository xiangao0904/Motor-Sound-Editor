---
title: Audio Editor
description: Edit loops, flatten pitch, and reduce selected spectral content in the dedicated audio editor.
---

# Audio Editor

Select a track with assigned audio in the project editor, then click the gear button next to the audio file field in Track Details to open **Audio Editor**. After editing, click **Save to Project** to replace that track's audio, then save the `.msep` file. Undo and Redo step through audio edits, and `Space` plays or pauses the preview except while typing in an input field.

The page has three tabs: **Loop Maker**, **Pitch Flattener**, and **Spectral Editor**. The Inspector on the right shows the file name, duration, sample rate, and channel count. If you leave with unsaved edits, a confirmation asks whether to discard them.

## 1. Loop Maker

Drag the waveform's start or end marker, or drag inside the selection to move it. Hold `Shift` while dragging to replace the selection, and scroll the waveform to zoom. The **Overview** strip can be clicked to jump to another region. Switch listening between the source, the current result, and the loop, and inspect the edge detail views to reduce clicks at the join. Loop playback continues across the join.

![Loop Maker tab with waveform selection, loop controls, and Inspector](/docs/audio-loop.png)

The tool strip under the waveform provides exact control:

- **Loop Start / Loop End**: numeric loop bounds in seconds, in 0.001 s steps.
- **Mode**: `Normal` or `Ping-pong`. Ping-pong plays the selection forward and then backward, so the rendered result is about twice as long.
- **Crossfade (ms)**: fade length at the loop join, default `8` ms. This field is disabled in Ping-pong mode.
- **Edge Nudge** in the Inspector moves either edge by **1 sample**, **1 ms**, or **10 ms** for final alignment.

Inspect phase and level near both edges, then click **Apply Loop**.

## 2. Pitch Flattener

The upper spectrogram shows the current audio; the lower one shows the flattened preview. The yellow path traces the **original pitch contour**. Pick two points on the same visible harmonic ridge and move the endpoints until the path follows it. Choose **Straight** for a line or **Bézier** for a curve with draggable handles.

![Pitch Flattener tab with current and preview spectrograms and Reference Points](/docs/audio-pitch.png)

The tool strip and Inspector add precise control:

- **End pitch difference**: the target shift in semitones, from `-72` to `72` in 0.1 steps. Very large corrections show a warning.
- **Clear Points**: remove the current reference points so you can pick new ones.
- **Reference Points** in the Inspector shows each point's time and frequency, the path type, and the current semitone difference.

Click **Update Preview** to render the correction, compare **Current / Result** with **Play**, then click **Apply Result**. A path that follows the actual harmonic ridge gives a more reliable correction.

## 3. Spectral Editor

![Spectral Editor tab with Region and Draw Path tools](/docs/audio-spectral.png)

Use **Region** to select a time and frequency area, or **Draw Path** to follow a sound ridge. **Reduction** controls attenuation from `0` to `60 dB`; **Path width** controls the affected frequency band from `0.5` to `24` semitones. Compare **Current / Result** with **Play**, remove the last selection or clear all selections, then apply the result. This is useful for local mechanical noise, fixed-band hum, and short unwanted sounds. Start with a modest reduction: nearby wanted frequencies can also be affected.
