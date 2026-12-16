---
sidebar_position: 7
title: vScriptValRenderGrid
description: "Draws a reference grid with optional axis lines."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValRenderGrid

Draws a reference grid with optional axis lines.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValRenderGrid.png" alt="vScriptValRenderGrid node" />
</div>

Draws H Divisions horizontal and V Divisions vertical lines over the input image, plus two optional axis lines.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| H Divisions | Integer | `10` | Number of horizontal divisions. |
| V Divisions | Integer | `10` | Number of vertical divisions. |
| Line Width | Float | `0.001` | Width of the lines. |
| Red | Float | `0.5` | Color for the grid. |
| Green | Float | `0.5` | Color for the grid. |

<details>
<summary>+11 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Blue | Float | `0.5` | Color for the grid. |
| Alpha | Float | `0.4` | Color for the grid. |
| Show Axes | Integer | `1` | Draws the two axis lines. |
| Axis X | Float | `0.5` | Position of the vertical axis. |
| Axis Y | Float | `0.5` | Position of the horizontal axis. |
| Axis Width | Float | `0.002` | Width of the axis lines. |
| Red | Float | `1.0` | Color for the grid. |
| Green | Float | `0.4` | Color for the grid. |
| Blue | Float | `0.2` | Color for the grid. |
| Alpha | Float | `1.0` | Color for the grid. |
| Input | Image | `—` | Image that the result is drawn onto. |

</details>

<details>
<summary>Read the full description</summary>

RenderGrid divides the image into H Divisions by V Divisions cells (default 10 by 10) and draws the grid lines with Line Width (default 0.001), color and Alpha (default 0.4).

Show Axes (default on) adds a vertical and a horizontal axis line at Axis X and Axis Y (default 0.5, the image center) with their own width, color and Alpha. Grid positions are fractions of the image width and height.

The grid is merged onto a copy of the Input image. Use it as an overlay while building point layouts. The ScriptVal and JSON versions give the same image; only the data socket type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="grid-over-a-render" label="Grid over a render" default>

```
vScriptValShapeRender.Output -> vScriptValRenderGrid.Input
vScriptValRenderGrid.Output -> MediaOut1.Input
```

</TabItem>
<TabItem value="grid-on-a-background" label="Grid on a background">

```
Background.Output -> vScriptValRenderGrid.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValRenderFlowField">vScriptValRenderFlowField</a>
  <a className="node-chip" href="./vScriptValRenderRadialBurst">vScriptValRenderRadialBurst</a>
  <a className="node-chip" href="./vScriptValShapeRender">vScriptValShapeRender</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
