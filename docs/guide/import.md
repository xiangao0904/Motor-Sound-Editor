---
title: Importing Projects
description: Import .msep projects and BVE, MTR, or OpenBVE motor sound sources into Motor Sound Editor.
---

# Importing Projects

On the Home screen, use **Import File** or drop a supported file onto the Home window. Use **Open File** only for native `.msep` projects.

![Home screen showing the Import File button](/docs/home-import.png)

## Supported entry files

| Source | Entry file | What is read |
| --- | --- | --- |
| Native project | `.msep` | Full project: metadata, tracks, curves, and packaged audio. |
| BVE | `vehicle.txt` | The `Sound` and `MotorNoise` sections, the referenced motor sound config and CSV tables, and the referenced audio. |
| MTR | `sound.cfg` | Motor sound entries plus `powerfreq.csv`, `powervol.csv`, `brakefreq.csv`, and `brakevol.csv` beside the config, and the referenced audio. |
| OpenBVE | `train.dat` | The four `#MOTOR_P1`, `#MOTOR_P2`, `#MOTOR_B1`, and `#MOTOR_B2` tables and their audio. |

## What happens during import

The importer reads the curves and referenced audio, then asks where to save an editable `.msep` project. Keep that `.msep` file if you want to continue editing: the external config files remain the source format, not the editor's working format.

For `train.dat`, only the four motor sound tables are imported. Other vehicle parameters such as acceleration, braking, and cab settings are not preserved as editable project data; the exported `train.dat` uses defaults. See [Export Workflow](/docs/guide/export).

If referenced audio is missing, the importer reports the missing filenames and still imports the curve data. You can assign replacement audio to the affected tracks afterward.

## Opening `.msep` files from the system

Double-clicking an `.msep` file in your file manager opens Motor Sound Editor and loads the project. If the app is already running, the file is forwarded to that instance instead of starting a second one.

## Common import errors

| Message | Meaning | What to check |
| --- | --- | --- |
| Only `.msep`, `vehicle.txt`, `sound.cfg`, or `train.dat` files can be imported | Unsupported entry file | Use one of the four supported entry files. |
| Missing required file: … | A referenced config, CSV table, or audio file was not found | Check that the source folder is complete and paths resolve. |
| Import source is incomplete: … | Required sections or entries are absent from the source config | Check the config file against the original simulator package. |
| Invalid CSV file: … | A curve table could not be parsed | Check the CSV file name and contents. |
| Project import failed | General failure | Confirm the file is intact and try again. |

See [Troubleshooting](/docs/guide/troubleshooting) for symptom-based help.
