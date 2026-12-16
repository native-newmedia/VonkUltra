---
sidebar_position: 6
title: vScriptValTangentVectorItem
description: "Draws a tangent line and a node at every point of a path."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValTangentVectorItem

Draws a tangent line and a node at every point of a path.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValTangentVectorItem.png" alt="vScriptValTangentVectorItem node" />
</div>

For each point of a 2D or 3D path, builds a line along the direction to the next point, with a polygon node at its end. Outputs the shapes and the path.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Max angle | Integer | `0` | Rotates each tangent by this angle. |
| Line length | Float | `1` | Base length of each tangent. |
| Scale Factor | Float | `1` | Multiplies the length. |
| Amplitude | Float | `0` | Strength of the wave added to the length. |
| Frequency | Float | `0` | Frequency of the wave. |

<details>
<summary>+8 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Phase | Float | `0` | Phase of the wave. |
| Damping Mode | Dropdown | `--` | --, DMP (damped sine), Sin, SQU (square), TRI (triangle), or SAW (sawtooth). |
| Damping | Float | `0` | Decay rate for DMP. |
| Node Sides | Float | `6` | Sides of the polygon at the tangent end. |
| Node Size | Float | `0.01` | Size of the polygon. |
| Node Rotation | Float | `0` | Rotation of the polygon. |
| Time | Float | `0` | Time value that drives the wave. |
| Path | DATATYPE | `—` | Path as a ScriptVal table of points, all 2D or all 3D, at least 2. |

</details>

<details>
<summary>Read the full description</summary>

TangentVectorItem takes the path from Path. The direction at each point goes toward the next point; the last point reuses the previous direction. The line length is Line length times Scale Factor (default 1 and 1).

Damping Mode adds a wave to the length: -- (none), DMP (damped sine), Sin, SQU, TRI or SAW, with Amplitude, Frequency, Damping, Phase and Time. Max angle rotates every tangent. Nodes are polygons with Node Sides (default 6), Size and Rotation.

The path must have at least 2 points, all with 2 or all with 3 values, or the node reports an error. Output holds the shapes and Output_Data returns the path. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="tangents-on-a-curve" label="Tangents on a curve" default>

```
vScriptValFromSpline.Output -> vScriptValTangentVectorItem.ArrayPath
vScriptValTangentVectorItem.Output -> vScriptValShapeRender.ArrayShape
vScriptValFromSpline.Output -> vScriptValShapeRender.ArrayPoint
```

</TabItem>
<TabItem value="smooth-path-first" label="Smooth path first">

```
vScriptValSubDividePath.Output -> vScriptValTangentVectorItem.ArrayPath
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="../Utility/vScriptValSubDividePath">vScriptValSubDividePath</a>
  <a className="node-chip" href="../Create/vScriptValFromSpline">vScriptValFromSpline</a>
  <a className="node-chip" href="../ShapeRender/vScriptValShapeRender">vScriptValShapeRender</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
