---
sidebar_position: 1
title: vScriptValCustom2DShapes
description: "Creates a built-in 2D outline from five libraries and outputs it as a shape."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValCustom2DShapes

Creates a built-in 2D outline from five libraries and outputs it as a shape.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValCustom2DShapes.png" alt="vScriptValCustom2DShapes node" />
</div>

Picks a ticks, lines, frames, symbols or others outline with Shape Type and Shape Selector, transforms it, and outputs a ScriptVal shape table.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Shape Type | Dropdown | `Ticks` | None, Ticks, Lines, Frames, Symbols, or Others. |
| Shape Selector | Integer | `1` | Which outline of the chosen set is used. |
| X Offset | Float | `—` | Moves the shape along X. Default 0. |
| Y Offset | Float | `—` | Moves the shape along X and Y. |
| Z Offset | Float | `—` | Moves the shape along Z. Default 0. |

<details>
<summary>+5 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| X Rotation | Float | `—` | Rotation about X in degrees. Default 0. |
| Y Rotation | Float | `—` | Rotation about Y in degrees. Default 0. |
| Z Rotation | Float | `—` | Rotates the shape. |
| XY Scale | Float | `0.05` | Uniform scale. |
| Input | DATATYPE | `—` | Data to process. |

</details>

<details>
<summary>Read the full description</summary>

Custom2DShapes builds one outline from a built-in library. Shape Type chooses the library (None, Ticks, Lines, Frames, Symbols or Others) and Shape Selector (1 to 100) chooses the item. A selector above the number of items in the library uses the last item.

The outline is then scaled by XY Scale (default 0.05), rotated about X, Y and Z in degrees, and moved by the X, Y and Z offsets. Scale is applied before rotation.

The output is a table holding the shape. Connect it to the shape input of a render node. Use None to output an empty shape. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="marks-at-points" label="Marks at points" default>

```
vScriptValPointsOnCircle.Output -> vScriptValShapeRender.ArrayPoint
vScriptValCustom2DShapes.Output -> vScriptValShapeRender.ArrayShape
Background.Output -> vScriptValShapeRender.Input
```

</TabItem>
<TabItem value="projected-points-with-symbols" label="Projected points with symbols">

```
vScriptValPointsOnGrid.Output -> vScriptValCameraProjection.ArrayA
vScriptValCameraProjection.Output -> vScriptValShapeRender.ArrayPoint
vScriptValCustom2DShapes.Output -> vScriptValShapeRender.ArrayShape
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValCustom3DShapes">vScriptValCustom3DShapes</a>
  <a className="node-chip" href="../ShapeRender/vScriptValShapeRender">vScriptValShapeRender</a>
  <a className="node-chip" href="./vScriptValRandomShape">vScriptValRandomShape</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
