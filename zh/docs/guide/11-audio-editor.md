---
title: 音频编辑器
description: 使用循环制作、音高拉平与频谱编辑工具处理轨道音频。
---

# 音频编辑器

在项目编辑器中选中一条已分配音频的轨道，点击 Track Details 中音频文件输入框旁的齿轮按钮，打开 **Audio Editor**。修改后点击 **Save to Project**，处理结果会作为当前轨道的音频写回项目；之后仍需保存 `.msep`。顶部的 Undo、Redo 可回退音频编辑步骤。按 `Space` 播放或暂停当前预览；在输入框中打字时不会触发播放。

页面包含三个页签：**Loop Maker**、**Pitch Flattener** 和 **Spectral Editor**。右侧 Inspector 显示文件名、时长、采样率和声道数。若带着未保存的修改离开，会弹出确认框询问是否丢弃。

## 1. Loop Maker

拖动波形中的起点、终点或整段选区，确定循环范围。按住 `Shift` 拖动可替换当前选区；在波形上滚动鼠标滚轮可缩放。下方的 **Overview** 可点击跳转到其他区域。监听模式可在原音、当前结果和循环段之间切换。循环播放会持续跨过接缝；用两端细节视图检查波形相位和音量，减少接缝处的爆音。

![Loop Maker 页签，显示波形选区、循环控制与 Inspector](/docs/audio-loop.png)

波形下方的工具条提供精确控制：

- **Loop Start / Loop End**：以秒为单位的循环边界，步进 0.001 秒。
- **Mode**：`Normal` 或 `Ping-pong`。Ping-pong 会先正放再倒放选区，因此生成的结果时长大约是普通模式的两倍。
- **Crossfade (ms)**：接缝处的淡入淡出长度，默认 `8` ms；Ping-pong 模式下该项不可编辑。
- Inspector 中的 **Edge Nudge**：可按 **1 采样点**、**1 ms** 或 **10 ms** 移动任一端点，用于最后对齐。

检查两端的相位和音量后，点击 **Apply Loop** 应用结果。

## 2. Pitch Flattener

上方显示原音频谱，下方显示拉平结果。黄色路径描述**原音的音高走向**：在同一条可见谐波纹路上选起点和终点，再拖动端点使路径贴合纹路。路径可切换 **Straight** 直线和 **Bézier** 曲线；后者可拖动控制柄。

![Pitch Flattener 页签，显示原音与预览频谱及 Reference Points](/docs/audio-pitch.png)

工具条与 Inspector 提供精确控制：

- **End pitch difference**：目标半音偏移量，范围 `-72` 到 `72`，步进 0.1。偏移过大会显示警告。
- **Clear Points**：清除当前参考点，便于重新选取。
- Inspector 中的 **Reference Points**：显示起点与终点的时间、频率、路径类型以及当前半音差值。

点击 **Update Preview** 生成预览，通过 **Current / Result** 与 **Play** 对照听感，再点击 **Apply Result**。路径越贴近实际谐波，音高校正越可靠。

## 3. Spectral Editor

![Spectral Editor 页签，显示 Region 与 Draw Path 工具](/docs/audio-spectral.png)

频谱工具用于削弱选定的频率内容。**Region** 在时间和频率上框选一块区域；**Draw Path** 沿声音纹路画线。**Reduction** 控制衰减量，范围 `0` 到 `60 dB`；**Path width** 控制路径作用的频率带宽，范围 `0.5` 到 `24` 半音。通过 **Current / Result** 与 **Play** 对比，可撤销最近一次选择或清空所有选择，确认后应用结果。

这个工具适合处理局部机械杂音、固定频段噪声和短时异响。它会衰减选中的频率内容，可能同时影响邻近的目标音；建议从较小衰减开始试听。
