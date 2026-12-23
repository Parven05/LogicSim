# Architecture

[Back to README](../README.md)

LogicSim represents a circuit as a set of Unity objects connected by references between input and output points. The workspace manages editing and delegates signal changes to each gate.

## Project structure

| Component | Responsibility |
| --- | --- |
| [SampleScene](../Assets/Scenes/SampleScene.unity) | Workspace, camera, UI and configured gate prefabs |
| [MainManager](../Assets/Scripts/MainManager.cs) | Node creation, selection, movement and connection editing |
| [Node](../Assets/Scripts/Node.cs) | Base class for gate objects and connector discovery |
| [PointIn](../Assets/Scripts/PointIn.cs) | One input connection and its wire |
| [PointOut](../Assets/Scripts/PointOut.cs) | Boolean output and references to its connected inputs |
| [Nodes](../Assets/Scripts/Nodes/) | Gate logic, buttons and RGB display |
| [SaveManager](../Assets/Scripts/SaveManager.cs) | Circuit serialization and restoration |
| [LineDraw](../Assets/LineDraw/Scripts/) | Visual wire rendering |
| [gdf](../gdf/) | Example JSON circuit files |

## Editing lifecycle

1. A workspace UI button calls SpawnNode with an index into the configured prefab array.
2. A node discovers its child input and output points during initialization.
3. MainManager raycasts in the workspace to select and drag nodes or connectors.
4. A connection updates the input's source reference and the output's list of recipients.
5. Signal updates propagate through connected nodes when their values change.

Nodes snap to a grid as they move. Wire endpoints are refreshed when a connected node changes position.

## Credits

LogicSim builds on [NodeLogic by MaximovInk](https://github.com/MaximovInk/NodeLogic). The project retains its node and circuit architecture, including the MaximovInk namespace.

See [circuit simulation](circuit-simulation.md) for gate behavior and persistence.