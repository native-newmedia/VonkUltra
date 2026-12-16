---
sidebar_position: 12
title: vScriptValRenderRadialBurst
description: "Draws lines that radiate from a center point."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValRenderRadialBurst

Draws lines that radiate from a center point.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValRenderRadialBurst.png" alt="vScriptValRenderRadialBurst node" />
</div>

Draws Count lines from Inner Radius to Outer Radius around Center X and Center Y.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Count | Integer | `24` | Number of lines. |
| Center X | Float | `0.5` | Horizontal center. |
| Center Y | Float | `0.5` | Vertical center. |
| Inner Radius | Float | `0.05` | Start radius of the lines. |
| Outer Radius | Float | `0.35` | End radius of the lines. |

<details>
<summary>+7 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Line Width | Float | `0.002` | Width of the lines. |
| Angle Offset | Float | `0.0` | Rotates all lines. |
| Red | Float | `1.0` | Color for the line. |
| Green | Float | `1.0` | Color for the line. |
| Blue | Float | `1.0` | Color for the line. |
| Alpha | Float | `1.0` | Color for the line. |
| Input | Image | `—` | Image that the result is drawn onto. |

</details>

<details>
<summary>Read the full description</summary>

RenderRadialBurst draws Count lines (default 24) evenly spaced around a full circle. Each line starts at Inner Radius (default 0.05) and ends at Outer Radius (default 0.35) from the center, which defaults to the middle of the image.

Angle Offset is added to every angle and is in radians, not degrees. The vertical radius is corrected by the image aspect so the burst stays round. Line Width defaults to 0.002.

The lines are merged onto a copy of the Input image with the chosen color and Alpha. The ScriptVal and JSON versions give the same image; only the data socket type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="burst-on-a-background" label="Burst on a background" default>

```
Background.Output -> vScriptValRenderRadialBurst.Input
vScriptValRenderRadialBurst.Output -> MediaOut1.Input
```

</TabItem>
<TabItem value="burst-under-a-render" label="Burst under a render">

```
vScriptValRenderRadialBurst.Output -> vScriptValShapeRender.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValRenderGrid">vScriptValRenderGrid</a>
  <a className="node-chip" href="./vScriptValRenderFlowField">vScriptValRenderFlowField</a>
  <a className="node-chip" href="../Create/vScriptValPointsOnCircle">vScriptValPointsOnCircle</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
