---
sidebar_position: 9
title: vScriptValRenderLineGraph
description: "Draws a line graph from a list of numbers, with optional filled area."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValRenderLineGraph

Draws a line graph from a list of numbers, with optional filled area.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValRenderLineGraph.png" alt="vScriptValRenderLineGraph node" />
</div>

Renders the Data values as a connected line over the input image. Fill Area adds a filled shape below the line.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Red | Float | `0.2` | Color for the line. |
| Green | Float | `0.8` | Color for the line. |
| Blue | Float | `1.0` | Color for the line. |
| Alpha | Float | `1.0` | Color for the line. |
| Line Width | Float | `0.003` | Width of the lines. |

<details>
<summary>+12 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Fill Area | Integer | `0` | Fills the area under the line. |
| Red | Float | `0.2` | Color for the line. |
| Green | Float | `0.6` | Color for the line. |
| Blue | Float | `1.0` | Color for the line. |
| Alpha | Float | `0.3` | Color for the line. |
| Normalize | Integer | `1` | Scales the values to fill the chart height. |
| Baseline Y | Float | `0.1` | Vertical position of the chart baseline. |
| Chart Height | Float | `0.8` | Height of the chart. |
| Margin Left | Float | `0.05` | Space left of the chart. |
| Margin Right | Float | `0.05` | Space right of the chart. |
| Input | Image | `—` | Image that the result is drawn onto. |
| Data | ScriptVal | `—` | Data to process. |

</details>

<details>
<summary>Read the full description</summary>

RenderLineGraph connects one point per entry of Data from Margin Left to the right margin (default 0.05 each). Normalize (default on) scales the values to the largest absolute value. The line sits above Baseline Y (default 0.1) and rises up to Chart Height (default 0.8). A point entry is read by its first value.

Line Width defaults to 0.003. Fill Area (default off) fills the area under the line with its own color and Alpha (default 0.3).

The graph is merged onto a copy of the Input image. Empty data returns the image unchanged. The ScriptVal and JSON versions give the same image; only the data socket type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="plot-a-list" label="Plot a list" default>

```
vScriptValList.Output -> vScriptValRenderLineGraph.Array
Background.Output -> vScriptValRenderLineGraph.Input
vScriptValRenderLineGraph.Output -> MediaOut1.Input
```

</TabItem>
<TabItem value="plot-a-smoothed-signal" label="Plot a smoothed signal">

```
vScriptValTemporalSmooth.Output -> vScriptValRenderLineGraph.Array
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValRenderHistogram">vScriptValRenderHistogram</a>
  <a className="node-chip" href="./vScriptValRenderScatterPlot">vScriptValRenderScatterPlot</a>
  <a className="node-chip" href="../Utility/vScriptValInfo">vScriptValInfo</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
