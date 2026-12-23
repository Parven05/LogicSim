# Circuit simulation

[Back to README](../README.md)

Each circuit connector stores a Boolean value. Inputs can have one connected output, while an output can feed multiple inputs.

## Gates

| Gate | Output |
| --- | --- |
| AND | True when both inputs are true |
| OR | True when either input is true |
| NOT | Inverts its input |
| NAND | Inverts AND |
| NOR | Inverts OR |
| XOR | True when the inputs differ |
| XNOR | True when the inputs match |

A [ToggleButton](../Assets/Scripts/Nodes/ToggleButton.cs) flips its output when clicked. A [PushButton](../Assets/Scripts/Nodes/PushButton.cs) is true while pressed. The [ColorDisplay](../Assets/Scripts/Nodes/ColorDisplay.cs) combines three Boolean inputs into red, green and blue channels.

## Signal propagation

When an output changes, the [PointOut.OnCircuitChanged()](../Assets/Scripts/PointOut.cs) method compares its value with the value of each connected input and forwards the new value. Then, the input calls the OnCircuitChange method of its parent node. A gate computes its result and notifies its output points.

For example, connect two toggles to an AND gate and its output to a display input. Turning both toggles on changes the output to true. Switching off either toggle changes the output to false.

The wire and connector colors are updated to reflect their Boolean states.

## Save and load

[SaveManager](../Assets/Scripts/SaveManager.cs) serializes a circuit to JSON under Application.dataPath/blueprints in the Editor and supported writable environments. A saved node records:

- Its prefab index and workspace position.
- Optional editable numeric and text values.
- The node and output connector indices connected to each of its inputs.

Restoration first creates every node and then reconstructs references between connectors. Example JSON files are available in [gdf](../gdf/). Some older examples may refer to prefab indices that differ from the current workspace configuration.

See [limitations](limitations.md) for signal propagation and file compatibility concerns.