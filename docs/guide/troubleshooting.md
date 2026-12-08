---
title: Troubleshooting
description: Fix common Motor Sound Editor problems with saving, preview, import, export, and the audio editor.
---

# Troubleshooting

## I cannot find the Save button

The editor has no visible Save button. Press `Ctrl+S` to save, or `Ctrl+Shift+S` for Save As. See [Project Details and Save](/docs/guide/project-details-and-save).

## I cannot open Project Details or the List Editor

Both are opened only from the editor's chart context menu. Right-click an empty area of the chart and choose **Project Details** or **Open list view editor**.

![Chart context menu with Project Details and Open list view editor](/docs/chart-context-menu.png)

## Preview is silent

Check the following:

1. Press `Space` to start playback.
2. The active track must have a `.wav` or `.ogg` file assigned.
3. The track must not be muted or hidden; hidden tracks are excluded from preview.
4. Switch the state buttons or use `W` / `S` to confirm you are listening in the expected mode.

See [Tracks and Audio](/docs/guide/tracks-and-audio).

## Export reports that there are no exportable tracks

At least one track must have audio assigned and must not be muted. Hiding a track only affects the editor view and does not exclude it from export.

## OpenBVE export warns about too many tracks

OpenBVE allows at most two simultaneous motor sounds per mode. Reduce some tracks' volume to zero in the overlapping speed ranges, or merge layers into fewer tracks before exporting. The warning reports the speed where the limit is exceeded.

## The exported `train.dat` sounds or behaves differently in the simulator

The exported `train.dat` contains default vehicle parameters so the file can be parsed. Merge the four `#MOTOR_*` sections, the `sound.cfg` motor entries, and the WAV files into your real train, then check acceleration, braking, car, and cab settings against the actual train data.

## An import reports missing audio or files

The importer reads referenced files relative to the entry file. Keep the config, CSV tables, and audio in the same package structure. Missing audio is reported by filename; curve data is still imported, and you can assign replacement audio afterward. See [Importing Projects](/docs/guide/import).

## MTR or BVE import fails on a CSV file

MTR import expects `powerfreq.csv`, `powervol.csv`, `brakefreq.csv`, and `brakevol.csv` next to `sound.cfg`. BVE import expects the motor noise CSV tables referenced by `vehicle.txt` and `motornoise.txt`. Check exact filenames and that the tables are not empty.

## Audio Editor changes disappeared

The Audio Editor edits a copy until you click **Save to Project**. After that, press `Ctrl+S` in the main editor to write the `.msep` file. Leaving the Audio Editor with unsaved edits asks whether to discard them.

## Loop joins click or pop

Use the edge detail views and **Edge Nudge** to align both ends, try a short **Crossfade**, or use Ping-pong mode. Listen to the **Loop** source to check the join before applying.

## The interface language is not in this documentation

The app UI offers English, 日本語, and 简体中文. This documentation site currently has English and Simplified Chinese pages. Change the UI language in **Settings** on the Home screen.
