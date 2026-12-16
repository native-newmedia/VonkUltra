---
sidebar_position: 13
title: vScriptValRenderScatterPlot
description: "Draws dots from a list of X, Y or X, Y, radius pairs."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValRenderScatterPlot

Draws dots from a list of X, Y or X, Y, radius pairs.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValRenderScatterPlot.png" alt="vScriptValRenderScatterPlot node" />
</div>

Renders one polygon dot for each entry of Data that has an X and a Y value.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Red | Float | `1.0` | Color for the point. |
| Green | Float | `0.4` | Color for the point. |
| Blue | Float | `0.2` | Color for the point. |
| Alpha | Float | `1.0` | Color for the point. |
| Point Radius | Float | `0.01` | Radius of each point. |

<details>
<summary>+3 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Point Sides | Integer | `16` | Sides of each point. |
| Input | Image | `—` | Image that the result is drawn onto. |
| Data | ScriptVal | `—` | Data to process. |

</details>

<details>
<summary>Read the full description</summary>

RenderScatterPlot draws a dot at each [x, y] entry of Data, in image-relative coordinates from 0 to 1. A third value scales the radius: the dot radius is Point Radius (default 0.01) times that value, or times 1 when it is missing. Entries with fewer than two values are skipped.

Point Sides (default 16, minimum 3) sets the polygon used for each dot. Color and Alpha are set in the point group.

The dots are merged onto a copy of the Input image. Empty data returns the image unchanged. The ScriptVal and JSON versions give the same image; only the data socket type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="plot-points" label="Plot points" default>

```
vScriptValPointsOnGrid.Output -> vScriptValRenderScatterPlot.Array
Background.Output -> vScriptValRenderScatterPlot.Input
vScriptValRenderScatterPlot.Output -> MediaOut1.Input
```

</TabItem>
<TabItem value="plot-a-circle" label="Plot a circle">

```
vScriptValPointsOnCircle.Output -> vScriptValRenderScatterPlot.Array
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValRenderLineGraph">vScriptValRenderLineGraph</a>
  <a className="node-chip" href="./vScriptValRenderHistogram">vScriptValRenderHistogram</a>
  <a className="node-chip" href="./vScriptValShapeRender">vScriptValShapeRender</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
