# Limitations

[Back to README](../README.md)

## Code structure and practices

- [MainManager](../Assets/Scripts/MainManager.cs) combines camera input, selection, node creation, property editing and circuit connections in one update loop. The circuit model is coupled to Unity objects and their visual components.
- Node relationships are mutable references, with no separate graph validation or simulation scheduler. A connection to an already-true output may leave an input stale because the connection operation does not explicitly copy its value.
- Gate updates call connected nodes synchronously. Feedback loops, such as an inverter wired to itself, can lead to recursive oscillation and a stack overflow.

## Persistence

- Save files identify gate types by their prefab-array index. Reordering or removing prefabs can make older files incompatible.
- Loading assumes that the saved node and connector indices are valid. If the JSON file is invalid or incompatible, it can fail partway through reconstruction.
- File operations use Application.dataPath, which may not be writable or suitable for persistent storage in exported builds, especially the web release.

See [circuit simulation](circuit-simulation.md) for the data and update flow.