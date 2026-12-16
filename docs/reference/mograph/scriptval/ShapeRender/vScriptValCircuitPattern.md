---
sidebar_position: 2
title: vScriptValCircuitPattern
description: "Draws a circuit-board pattern of angled lines, nodes and optional pulses."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValCircuitPattern

Draws a circuit-board pattern of angled lines, nodes and optional pulses.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValCircuitPattern.png" alt="vScriptValCircuitPattern node" />
</div>

Generates a grid of points, connects them with orthogonal or 45 degree lines, and draws nodes and moving pulses. Can output a shape.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Random Seed | Integer | `42` | Seed of the random generator. |
| Line Angle Mode | Dropdown | `Orthogonal` | Orthogonal, 45 Degree, or Both. |
| Grid Rows | Integer | `5` | Rows of the grid. |
| Grid Cols | Integer | `5` | Columns of the grid. |
| Center | Point | `—` | Center position. |

<details>
<summary>+27 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Thickness | Float | `0.003` | Line thickness. |
| Rotation | Float | `0.0` | Rotates the pattern. |
| Scale | Float | `0.1` | Size of the grid cells. |
| Scroll Grid | Float | `0` | Shifts the grid. |
| Show Nodes | Float | `0` | Draws a node at each point. |
| Show Nodes Outline  | Float | `1` | Draws the nodes as outlines. |
| Input Source | Dropdown | `Default` | Default, Custom, or Random node shape. |
| Nodes Shape | Integer | `1.0` | Node shape number from 1 to 3. |
| Nodes Size | Float | `1.0` | Size of the nodes. |
| Nodes Thickness | Float | `0.003` | Outline thickness of the nodes. |
| Nodes Count | Integer | `10` | Number of nodes. |
| Red | Float | `0.25` | Color for the node. |
| Green | Float | `0.57` | Color for the node. |
| Blue | Float | `0.96` | Color for the node. |
| Filter | Dropdown | `Gaussian` | Filter used when the shape is drawn: Box, Bartlett, Multi-box or Gaussian (default). |
| Soft Edge | Float | `0` | Softness of the edge. Default 0. |
| Line Type | Dropdown | `Solid` | Solid, Dash, Dot, Dash Dot, or Dash Dot Dot. |
| Join Type | Dropdown | `2.0` | Bevel or Round corners. |
| Show Pulse | Float | `0` | Draws a moving pulse along the lines. |
| Pulse Thickness | Float | `0.002` | Thickness of the pulse. |
| Pulse Speed | Float | `0.0` | Speed of the pulse. |
| Pulse Length | Float | `0.1` | Length of the pulse. |
| Red | Float | `0.0` | Color for the node. |
| Green | Float | `0.0` | Color for the node. |
| Blue | Float | `0.75` | Color for the node. |
| Input | Image | `—` | Image that the result is drawn onto. |
| Custom Shape | ScriptVal | `—` | Shape used when Input Source is Custom. |

</details>

<details>
<summary>Read the full description</summary>

CircuitPattern builds a Grid Rows by Grid Cols grid (default 5 by 5) and connects its points with lines. Line Angle Mode is Orthogonal (default), 45 Degree or Both. The Random Seed (default 42) makes the layout repeatable, and Scroll Grid moves it.

Thickness (default 0.003), Line Type (Solid, Dash, Dot, Dash Dot, Dash Dot Dot) and Join Type (Bevel or Round) style the lines. Show Nodes adds markers with Nodes Shape, Size, Thickness and Count (default 10). Show Pulse adds moving highlights with Pulse Thickness, Speed (default 0) and Length (default 0.1).

Input Source is Default, Custom or Random. Custom reads a shape from the Custom Shape input. Output draws on the Input image, Shape outputs the pattern as a shape, and ScriptVal outputs it as a table. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="circuit-pattern-over-a-background" label="Circuit pattern over a background" default>

```
Background.Output -> vScriptValCircuitPattern.Input
vScriptValCircuitPattern.Output -> MediaOut1.Input
```

</TabItem>
<TabItem value="use-the-shape" label="Use the shape">

```
vScriptValCircuitPattern.Shape -> vScriptValShapeRender.ArrayShape
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValCircuitAbstract">vScriptValCircuitAbstract</a>
  <a className="node-chip" href="./vScriptValRenderGrid">vScriptValRenderGrid</a>
  <a className="node-chip" href="./vScriptValRenderFlowField">vScriptValRenderFlowField</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
