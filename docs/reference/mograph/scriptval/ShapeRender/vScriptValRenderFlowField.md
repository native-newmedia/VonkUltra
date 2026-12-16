---
sidebar_position: 6
title: vScriptValRenderFlowField
description: "Draws a grid of short line segments rotated by animated noise."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValRenderFlowField

Draws a grid of short line segments rotated by animated noise.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValRenderFlowField.png" alt="vScriptValRenderFlowField node" />
</div>

Renders Rows by Columns line segments over the input image. Each segment is rotated by smooth 3D value noise that can animate over time.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Rows | Integer | `20` | Rows of line segments. |
| Columns | Integer | `35` | Columns of line segments. |
| Line Length | Float | `0.025` | Length of each segment. |
| Line Width | Float | `0.002` | Width of the lines. |
| Noise Scale | Float | `3.0` | Scale of the noise. |

<details>
<summary>+8 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Noise Offset X | Float | `0.0` | Shifts the noise along X. |
| Noise Offset Y | Float | `0.0` | Shifts the noise along Y. |
| Animation Speed | Float | `0.0` | Speed at which the noise moves over time. |
| Red | Float | `1.0` | Color for the line. |
| Green | Float | `1.0` | Color for the line. |
| Blue | Float | `1.0` | Color for the line. |
| Alpha | Float | `1.0` | Color for the line. |
| Input | Image | `—` | Image that the result is drawn onto. |

</details>

<details>
<summary>Read the full description</summary>

RenderFlowField places Rows (default 20) by Columns (default 35) segments on an even grid with a 5 percent margin. The angle of each segment comes from 3D value noise times a full turn, sampled at the grid position times Noise Scale (default 3), plus Noise Offset X and Y.

Animation Speed (default 0) moves the noise along its third axis with the render time, so segments turn over time. Line Length (default 0.025) is the full length of a segment. Line Width (default 0.002), color and Alpha are set in the line group.

The result is merged onto a copy of the Input image. Positions use image-relative coordinates from 0 to 1. The ScriptVal and JSON versions give the same image; only the data socket type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="flow-field-over-a-background" label="Flow field over a background" default>

```
Background.Output -> vScriptValRenderFlowField.Input
vScriptValRenderFlowField.Output -> MediaOut1.Input
```

</TabItem>
<TabItem value="layer-with-a-grid" label="Layer with a grid">

```
vScriptValRenderGrid.Output -> vScriptValRenderFlowField.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValRenderGrid">vScriptValRenderGrid</a>
  <a className="node-chip" href="./vScriptValRenderRadialBurst">vScriptValRenderRadialBurst</a>
  <a className="node-chip" href="../Modify/vScriptValPerlin3Noise">vScriptValPerlin3Noise</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
