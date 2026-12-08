---
title: Getting Started
description: Get started with Motor Sound Editor for BVE and openBVE by installing the app, creating a project, previewing curves, and exporting audio.
---

# Getting Started

Motor Sound Editor lets you design layered motor sound projects in a visual editor. Its main workflows are project authoring, real-time preview, and export packaging.

![Motor Sound Editor home screen](/homepage.png)

## 1. Preparation

### Operating system

Motor Sound Editor supports **Windows** and **macOS**.

### Download and install

- **Get the app**: Open the [releases page](https://github.com/xiangao0904/Motor-Sound-Editor/releases) and download the latest installer for Windows or macOS.
- **Install**: Open the downloaded package and follow the installation prompts for your operating system.

### Example files

If you want working `.msep` projects to inspect right away, start with these examples:

- [caf_train_sound.msep](https://github.com/xiangao0904/Motor-Sound-Editor/releases/download/v1.0.0/caf_train_sound.msep) — Contributor: K.L1
- [class323.msep](https://github.com/xiangao0904/Motor-Sound-Editor/releases/download/v1.0.0/class323.msep) — Contributor: LX9702

### Data and assets

- **Assets**: Prepare at least one motor sound source file in `.wav` or `.ogg`.
- **Parameters**: Prepare the train's maximum speed and acceleration. In the current build, acceleration is also used as brake deceleration, so there is no separate input for it.

## 2. Core workflow

You can experience the main features of the app through these six steps:

### Step 1: Create a project

![New project](/docs/newproject.png)

1. Launch the app and click **New Project** on the Home screen.
2. Enter a project name such as `MyTrainMotor`.
3. Set defaults such as **Max Speed** and **Acceleration**.
4. Confirm and enter the editor.

### Step 2: Manage tracks and import audio

![Import audio](/docs/importaudio.png)

1. In **Track Layers**, make sure there is an active track.
2. In **Track Details**, click the file picker icon.
3. Choose a `.wav` or `.ogg` audio file.

### Step 3: Draw pitch and volume curves

![Draw curves](/docs/trackline.png)

1. Switch to **Keyframe** mode in the toolbar.
2. Add keyframes for **Traction Pitch** and **Traction Volume** in the chart. Left click adds a point and right click removes one.
3. For finer control, switch to **Move** mode to drag keyframes or edit values directly in **List Editor**.

### Step 4: Preview in real time

![Real-time preview](/docs/rt-preview.png)

1. Press `Space` to start playback.
2. Use `W` to move the state toward traction and `S` to move it toward brake.
3. Adjust **Current Speed** in the left toolbar, or double-click an empty area of the chart to set the preview speed quickly.

### Step 5: Save the project

- Press `Ctrl+S` to save the project as `.msep`.
- `.msep` is the app's native project format. It packages project settings, curve data, and audio assets together so the project stays portable and editable.

### Step 6: Export a BVE package

![BVE export package output in Motor Sound Editor](/docs/output.png)

1. Click **Export** in the editor's left toolbar, or use **Export** in a project card's right-click menu on Home.
2. Choose **BVE** in the dialog.
3. Select a sample rate, usually `44100 Hz`.
4. The app generates a `.zip` package containing the required BVE files such as `vehicle.txt`, `motornoise.txt`, and converted WAV audio.

## 3. Common shortcuts

A small set of shortcuts already covers most of the daily editing loop:

| Shortcut | Action |
| :--- | :--- |
| **Space** | Play / pause preview |
| **W** | Move the state toward traction |
| **S** | Move the state toward brake |
| **Ctrl+S** | Save the project |
| **Ctrl+Z / Ctrl+Y** | Undo / redo |
| **Delete** | Delete the selected keyframe |
