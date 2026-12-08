---
title: 导入工程
description: 将 .msep 工程以及 BVE、MTR、OpenBVE 电机音效源导入 Motor Sound Editor。
---

# 导入工程

在首页点击 **Import File**，或把支持的文件拖放到首页窗口。**Open File** 仅用于打开原生 `.msep` 工程。

![首页中的 Import File 按钮](/docs/home-import.png)

## 支持的入口文件

| 来源 | 入口文件 | 读取内容 |
| --- | --- | --- |
| 原生工程 | `.msep` | 完整工程：元数据、轨道、曲线与打包音频。 |
| BVE | `vehicle.txt` | `Sound` 与 `MotorNoise` 段，引用的音效配置、CSV 曲线表和音频。 |
| MTR | `sound.cfg` | 电机音效条目，以及配置同目录下的 `powerfreq.csv`、`powervol.csv`、`brakefreq.csv`、`brakevol.csv` 和引用的音频。 |
| OpenBVE | `train.dat` | `#MOTOR_P1`、`#MOTOR_P2`、`#MOTOR_B1`、`#MOTOR_B2` 四组表及其音频。 |

## 导入过程

导入器会读取曲线与引用的音频，然后询问把可编辑的 `.msep` 工程保存到哪里。外部配置文件仍是原始来源格式，不是编辑器的工作格式；若要继续编辑，请保留生成的 `.msep` 文件。

对于 `train.dat`，只有四组电机音效表会被导入。加速度、制动、驾驶室等车辆参数不会作为可编辑工程数据保留；导出的 `train.dat` 使用默认参数，详见[导出流程](/zh/docs/guide/export)。

如果引用的音频缺失，导入器会按文件名报告缺失项，但曲线数据仍会导入。之后可以为受影响的轨道重新分配音频。

## 从系统打开 `.msep`

在文件管理器中双击 `.msep` 文件会启动 Motor Sound Editor 并加载工程。如果应用已在运行，文件会转交给已有实例，而不会启动第二个窗口。

## 常见导入错误

| 提示 | 含义 | 检查项 |
| --- | --- | --- |
| Only `.msep`, `vehicle.txt`, `sound.cfg`, or `train.dat` files can be imported | 入口文件不受支持 | 使用上述四种入口文件之一。 |
| Missing required file: … | 引用的配置、CSV 表或音频未找到 | 检查源文件目录是否完整、路径是否可解析。 |
| Import source is incomplete: … | 源配置缺少必需段或条目 | 对照原模拟器包检查配置文件。 |
| Invalid CSV file: … | 曲线表无法解析 | 检查 CSV 文件名与内容。 |
| Project import failed | 一般性失败 | 确认文件完好后重试。 |

按症状排查请见[故障排查](/zh/docs/guide/troubleshooting)。
