---
sidebar_position: 1
title: vScriptValCircuitAbstract
description: "Draws abstract circuit lines and nodes between generated points."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValCircuitAbstract

Draws abstract circuit lines and nodes between generated points.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValCircuitAbstract.png" alt="vScriptValCircuitAbstract node" />
</div>

Generates points with a radial, grid, organic or mixed pattern, connects nearby points in one of nine line styles, thins them out and draws lines and nodes.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Random Seed | Integer | `42` | Seed of the random generator. |
| Pattern Type | Dropdown | `Radial` | Radial, Grid, Organic, or Mixed point layout. |
| Connection Style | Dropdown | `Manhattan` | Shape of the connecting lines (Manhattan, Curved, Circular Arc, and others). |
| No Duplicate Connections | Float | `1.0` | Skips connections that already exist. |
| Curvature | Float | `0.0` | Amount of curve in curved connection styles. |

<details>
<summary>+22 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Reach distance | Float | `0.3` | Maximum distance of a connection. |
| Point Density | Float | `0.5` | Number of points. |
| Max Connections | Integer | `4` | Largest number of connections from one point. Default 4. |
| Point Jitter | Float | `0.0` | Random offset of the points. |
| Center | Point | `—` | Center of the pattern in image coordinates. |
| Global Scale  | Float | `0.5` | Overall size. |
| Line Thickness | Float | `0.003` | Thickness of the circuit lines. |
| Growth Iterations | Integer | `1` | Number of times extra connections are added. |
| Trim Factor | Float | `0.3` | Share of connections removed. |
| Trace Red | Float | `0.2` | Red level of the line color. Range 0 to 1. |
| Trace Green | Float | `0.8` | Green level of the line color. Range 0 to 1. |
| Trace Blue | Float | `1.0` | Blue level of the line color. Range 0 to 1. |
| Show Nodes | Float | `0` | Draws a node at each point. |
| Node Shape | Dropdown | `Circle` | Circle, Square, Triangle, or Custom. |
| Node Size | Float | `0.02` | Size of the nodes. |
| Node Red | Float | `0.1` | Red level of the node color. Range 0 to 1. |
| Node Green | Float | `0.9` | Green level of the node color. Range 0 to 1. |
| Node Blue | Float | `1.0` | Blue level of the node color. Range 0 to 1. |
| Line Type | Dropdown | `Solid` | Solid, Dash, Dot, Dash Dot, or Dash Dot Dot. |
| Join Type | Dropdown | `2.0` | Bevel or Round corners. |
| Input | Image | `—` | Image that the result is drawn onto. |
| Custom Shape | ScriptVal | `—` | Shape used when Node Shape is Custom. |

</details>

<details>
<summary>Read the full description</summary>

CircuitAbstract creates points with Pattern Type (Radial, Grid, Organic or Mixed), Point Density (default 0.5), Point Jitter and Global Scale (default 0.5) around Center, using Random Seed (default 42). Each point is connected to neighbors within Reach distance (default 0.3), up to Max Connections (default 4).

Connection Style sets the line shape: Manhattan (default), Curved, Circular Arc, Slanted Manhattan, Spiral, Wavy, Diagonal, Rounded Manhattan or Smooth Curved. No Duplicate Connections is on by default. Growth Iterations adds more connections and Trim Factor (default 0.3) removes some.

Show Nodes adds Circle, Square, Triangle or Custom nodes. Line Thickness defaults to 0.003. Line Type and Join Type style the lines. The result is drawn on the Input image. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="circuit-lines-over-a-background" label="Circuit lines over a background" default>

```
Background.Output -> vScriptValCircuitAbstract.Input
vScriptValCircuitAbstract.Output -> MediaOut1.Input
```

</TabItem>
<TabItem value="custom-node-shape" label="Custom node shape">

```
vScriptValCustom2DShapes.Output -> vScriptValCircuitAbstract.JSONCustomShape
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValCircuitPattern">vScriptValCircuitPattern</a>
  <a className="node-chip" href="./vScriptValRenderFlowField">vScriptValRenderFlowField</a>
  <a className="node-chip" href="../Shapes/vScriptValCustom2DShapes">vScriptValCustom2DShapes</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
