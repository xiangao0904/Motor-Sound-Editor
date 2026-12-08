---
title: Settings
description: Change the app language, keyframe snap steps, and chart grid line counts in Motor Sound Editor.
---

# Settings

Open **Settings** from the Home screen sidebar. Changes apply immediately and are stored locally in the app's settings (not inside a `.msep` project), so they persist across restarts and projects.

![Settings dialog with language, shift snap, and grid line count fields](/docs/settings-dialog.png)

## Language

The app UI ships with **English**, **日本語**, and **简体中文**. Pick the language you want from the dropdown; the interface updates at once. This documentation site currently offers English and Simplified Chinese only.

## Shift snap

These values control the step used when you hold `Shift` while dragging keyframes:

| Setting | Default | Notes |
| --- | --- | --- |
| X step (speed) | `0.5` km/h | Minimum `0.01` |
| Y step (value) | `0.2` | Minimum `0.01` |

Holding `Ctrl` while dragging snaps to the chart grid instead. See [Keyboard Shortcuts](/docs/guide/shortcuts).

## Chart grid

Grid line counts are independent for the speed axis, the Pitch chart, and the Volume chart:

| Setting | Default | Range |
| --- | --- | --- |
| X axis line count | `13` | 2–64 |
| Pitch Y line count | `6` | 2–64 |
| Volume Y line count | `6` | 2–64 |

Line counts include both edge lines. These settings affect how the chart is drawn; they do not change curve data or export output.
