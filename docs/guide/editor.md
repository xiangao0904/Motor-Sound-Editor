---
title: Editor Workspace
description: Understand the Motor Sound Editor workspace for BVE motor sound editing, including tools, track layers, curve graphs, and live preview controls.
---

# Editor Workspace

The editor workspace is the core operating environment of Motor Sound Editor. It is where you manage sound tracks, assign audio assets, and fine-tune how pitch and volume change across traction and braking behavior.

![Annotated editor screen](/docs/lablededit.png)

The workspace is divided into four main regions:

1. **Toolbar**: a vertical strip on the left for tool modes, preview speed, and project actions.
2. **Track Sidebar**: the panel on the right for managing tracks, audio files, and track state.
3. **Main Workspace**: the central chart area for curve editing and keyframe work.
4. **Status Bar**: the bottom bar for real-time preview and speed/state control.

## 1. Toolbar

The left toolbar contains the global controls that affect how you interact with the workspace.

![Annotated Motor Sound Editor toolbar](/docs/tools.png)

- **Tool Mode** decides how you interact with curves and keyframes.
  - **Select** is the default mode for choosing keyframes.
  - **Move** lets you drag the selected keyframe and change its position and value.
  - **Keyframe** lets you insert a keyframe with left click or remove one quickly with right click.
- **Current Speed** sets the speed used by the preview engine. Type an exact km/h value here, or double-click an empty area of the chart to set it quickly.
- **Snap** can be enabled temporarily by holding `Shift`. The current defaults snap speed to multiples of `0.5` and values to multiples of `0.2`.
- **Export** opens the export dialog. **Return Home** goes back to the project gallery and asks for confirmation if the project has unsaved changes.

## 2. Track Sidebar

The sidebar combines ideas from layer management and mixing so you can organize every motor-sound track in the project.

![Track sidebar](/docs/trackbar.png)

- **Track List** shows every track in the current project. Clicking a track makes it the **active track**, and the main chart updates to show that track's curves.
- **Asset Assignment** lets you assign or replace the local audio file used by a track.
- **Track Controls** include:
  - **Show / Hide** to control whether the track is visible in the chart.
  - **Mute** to temporarily silence the track during preview.
- **Track actions**: the `+` and `−` buttons beside the track list add a new track or delete the active track.
- **Keyframe details**: when a keyframe is selected, the lower Track Details area shows editable **X** (speed, km/h) and **Y** (value) fields, plus a **Delete Selected Point** button.

## 3. Main Workspace

This is the core area for editing dynamic sound behavior. The horizontal axis represents speed, while the vertical axis represents pitch or volume.

![Workspace](/docs/labledworkspace.png)

Each track keeps two independent curve environments:

- **Traction / Brake** for acceleration and braking behavior.
- **Pitch** curves for playback-rate or frequency change.
- **Volume** curves for loudness change across the speed range.

At the moment, the data model stores only dedicated **Traction** and **Brake** curve sets. During preview, **Coasting** still uses the traction-side curves.

## 4. Status Bar

The bottom bar is used for real-time preview and simulator-state control.

![Status bar](/docs/statusbar.png)

- **Play / Pause** starts or stops the preview engine.
- **State buttons** switch between **Traction**, **Coasting**, and **Brake** so you can check how the sound transitions between train states. You can also use `W` and `S`.
- **Max Speed** and **Acceleration** are editable here. Max Speed defines the chart's speed range; in the current build, Acceleration also sets the project's brake deceleration. The app version is shown at the far right.

## 5. Chart context menu

Right-clicking an empty area of the chart opens a context menu with three actions:

![Chart context menu showing Project Details, Add keyframe here, and Open list view editor](/docs/chart-context-menu.png)

- **Project Details** — opens the project statistics dialog described in [Project Details and Save](/docs/guide/project-details-and-save).
- **Add keyframe here** — inserts a keyframe at the clicked speed on the active track.
- **Open list view editor** — opens the [List Editor](/docs/guide/list-editor).

In the current build, Project Details and the List Editor can only be opened from this menu.
