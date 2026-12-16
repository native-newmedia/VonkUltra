---
sidebar_position: 8
title: vScriptValRenderHistogram
description: "Draws a bar chart from a list of numbers."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValRenderHistogram

Draws a bar chart from a list of numbers.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValRenderHistogram.png" alt="vScriptValRenderHistogram node" />
</div>

Renders one bar per value of the Data array over the input image.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Red | Float | `0.2` | Color for the bar. |
| Green | Float | `0.6` | Color for the bar. |
| Blue | Float | `1.0` | Color for the bar. |
| Alpha | Float | `1.0` | Color for the bar. |
| Bar Width | Float | `0.8` | Width of each bar. |

<details>
<summary>+7 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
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

RenderHistogram draws one bar for every entry of Data, spread across the width between Margin Left and Margin Right (default 0.05 each). Bar Width (default 0.8) is the fraction of each slot that the bar fills. A point entry is read by its first value.

Normalize (default on) divides the values by the largest absolute value. The bars rise from Baseline Y (default 0.1) up to Chart Height (default 0.8) times the normalized value. Negative values give no bar. With Normalize off, values are used as they are.

An empty Data array returns the image unchanged. Bars are merged onto a copy of the Input image. The ScriptVal and JSON versions give the same image; only the data socket type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="chart-a-list-of-values" label="Chart a list of values" default>

```
vScriptValList.Output -> vScriptValRenderHistogram.Array
Background.Output -> vScriptValRenderHistogram.Input
vScriptValRenderHistogram.Output -> MediaOut1.Input
```

</TabItem>
<TabItem value="chart-the-values-of-a-mask" label="Chart the values of a mask">

```
vScriptValInfo.Output -> vScriptValRenderHistogram.Array
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValRenderLineGraph">vScriptValRenderLineGraph</a>
  <a className="node-chip" href="./vScriptValRenderScatterPlot">vScriptValRenderScatterPlot</a>
  <a className="node-chip" href="../Utility/vScriptValInfo">vScriptValInfo</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
