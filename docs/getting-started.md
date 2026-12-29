# Getting started

[Back to README](../README.md)

## Requirements

- Unity Hub and Unity Editor 6000.1.5f1, matching [ProjectVersion.txt](../ProjectSettings/ProjectVersion.txt).
- Git and network access for restoring Unity packages.
- Use the right Unity build support module when you export a standalone or web build.

Package versions are recorded in [manifest.json](../Packages/manifest.json) and the package lock file.

## Build and run

```powershell
git clone https://github.com/Parven05/LogicSim.git
cd LogicSim
```

1. In Unity Hub, add the local project folder and open it using Unity 6000.1.5f1.
2. Wait for asset import and package restoration to finish.
3. In the Project window, open [SampleScene.unity](../Assets/Scenes/SampleScene.unity).
4. Press **Play** to run the project in the Editor.

To export a build, open **File > Build Profiles**, select Web, and check the scene list. Keep **SampleScene** enabled in the scene list. Select **Build**, then choose an output directory.

## First run

Use the workspace controls to spawn gates. Hold the left mouse button and drag a gate to position it. Drag from an output connector to an input connector. Click a toggle or hold a push button to change the circuit state.

| Input | Action |
| --- | --- |
| Middle mouse drag | Pan the camera |
| Right mouse drag horizontally | Change zoom |
| Delete | Remove the selected gate |
| D | Duplicate the selected gate |
| Clear button | Remove the circuit |

## Troubleshooting

| Problem | Check |
| --- | --- |
| Editor version mismatch | Use the recorded version to avoid unnecessary asset and package migrations. |
| Missing package or scripts | Allow the Package Manager to restore dependencies and inspect the Console. |
| Blank scene or missing UI | Open the configured scene, enter Play mode and check component references in the Inspector. |

Avoid feedback loops such as connecting an inverter to itself. They can crash the simulator. Saving may be unavailable in the web build.
