---
title: 故障排查
description: 解决 Motor Sound Editor 中保存、试听、导入、导出与音频编辑的常见问题。
---

# 故障排查

## 找不到保存按钮

编辑器没有可见的保存按钮。按 `Ctrl+S` 保存，或按 `Ctrl+Shift+S` 另存为。详见[项目详情与保存](/zh/docs/guide/project-details-and-save)。

## 打不开项目详情或列表编辑器

两者都只能通过编辑器的图表右键菜单打开。在图表空白处点击右键，选择 **Project Details** 或 **Open list view editor**。

![图表右键菜单中的 Project Details 与 Open list view editor](/docs/chart-context-menu.png)

## 试听没有声音

请依次检查：

1. 是否已按 `Space` 开始播放。
2. 当前轨道是否已分配 `.wav` 或 `.ogg` 音频文件。
3. 轨道是否处于静音或隐藏状态；隐藏的轨道不会参与试听。
4. 通过状态按钮或 `W` / `S` 确认当前监听的运行状态是否符合预期。

详见[轨道与音频](/zh/docs/guide/tracks-and-audio)。

## 导出提示没有可导出的轨道

至少需要一条已分配音频且未静音的轨道。隐藏轨道只影响编辑器视图，不会把它排除在导出之外。

## OpenBVE 导出提示轨道过多

OpenBVE 在每种状态下最多同时播放两路电机音。可以在重叠的速度区间把部分轨道音量降为零，或先合并音层再导出。提示信息会给出超限的速度。

## 导出的 `train.dat` 在模拟器里表现不对

导出的 `train.dat` 包含默认车辆参数，仅用于保证文件可解析。请把四组 `#MOTOR_*` 数据、`sound.cfg` 的电机条目与 WAV 文件合并进真实车辆，并根据车辆数据检查加速度、制动、车厢与驾驶室设置。

## 导入时提示音频或文件缺失

导入器按入口文件的相对路径查找引用文件。请保持配置、CSV 表与音频处于同一套目录结构中。缺失音频会按文件名报告，但曲线数据仍会导入，之后可以重新分配音频。详见[导入工程](/zh/docs/guide/13-import)。

## MTR 或 BVE 导入 CSV 失败

MTR 导入要求 `sound.cfg` 同目录下存在 `powerfreq.csv`、`powervol.csv`、`brakefreq.csv`、`brakevol.csv`。BVE 导入要求 `vehicle.txt` 与 `motornoise.txt` 引用的电机噪声 CSV 表完整。请检查文件名是否完全一致、表格是否为空。

## 音频编辑器的修改消失了

音频编辑器在处理前编辑的是副本，必须点击 **Save to Project** 才会写回轨道；之后还要在主编辑器按 `Ctrl+S` 保存 `.msep`。带着未保存修改离开音频编辑器时会询问是否丢弃。

## 循环接缝有爆音

用两端细节视图和 **Edge Nudge** 对齐接缝，尝试较短的 **Crossfade**，或改用 Ping-pong 模式。应用前先用 **Loop** 监听模式检查接缝。

## 文档里找不到界面语言

应用界面提供 English、日本語 和简体中文，本中文文档站目前只有英文与简体中文页面。可在首页 **Settings** 中切换界面语言。
