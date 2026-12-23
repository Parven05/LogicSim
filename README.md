# LogicSim

[![AI-DECLARATION: assist](https://img.shields.io/badge/䷼%20AI--DECLARATION-assist-fef9c3?labelColor=fef9c3)](https://ai-declaration.md)
[![Maintenance: inactive](https://img.shields.io/badge/maintenance-inactive-orange)](#project-status)

A 2D logic gate simulator made in Unity for learning digital circuits. It builds on [NodeLogic](https://github.com/MaximovInk/NodeLogic) by MaximovInk and provides an interactive circuit workspace.

![LogicSim preview](https://github.com/user-attachments/assets/09a52a72-5c4b-48fb-ac20-b2d8792ae1f8)

## Features

- Interactive gate placement and wire connections
- AND, OR, NOT, NAND, NOR, XOR and XNOR gates
- Toggle buttons, push buttons and RGB displays
- Camera panning, zoom and circuit clearing
- JSON circuit save and load

## Getting started

Requires Unity 6000.1.5f1.

1. Clone this repository and open its root folder in Unity Hub.
2. Let Unity restore the project packages and open [SampleScene.unity](Assets/Scenes/SampleScene.unity).
3. Enter Play mode.

Play the [web release](https://parven.itch.io/logic-sim).

Follow the [setup guide](docs/getting-started.md) for detailed instructions.

## Documentation

| Guide | Description |
| --- | --- |
| [Getting started](docs/getting-started.md) | Unity setup, web release and workspace controls |
| [Architecture](docs/architecture.md) | Nodes, connectors, workspace and scene structure |
| [Circuit simulation](docs/circuit-simulation.md) | Logic evaluation, signal propagation and save files |
| [Limitations](docs/limitations.md) | Circuit updates, persistence and code organization |

## Project status

Development and maintenance of this project have ended. The source code and documentation are available for learning and reference. You can also fork the project and improve it under its license.

## AI declaration

The project was developed without AI assistance. AI was used only for documentation. See the [AI declaration](AI-DECLARATION.md) for details.

## License

Licensed under the [GNU General Public License v3.0](LICENSE).