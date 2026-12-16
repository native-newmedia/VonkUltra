---
sidebar_position: 20
title: vScriptValTaperedShape
description: "Draws a path as a tapered shape with caps and optional gradient color."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValTaperedShape

Draws a path as a tapered shape with caps and optional gradient color.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValTaperedShape.png" alt="vScriptValTaperedShape node" />
</div>

Draws a ribbon along a list of points whose radius runs from Start Width to End Width between Taper Start and Taper End.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Taper Start | Float | `0.0` | Path position where the taper starts. |
| Taper End | Float | `1.0` | Path position where the taper ends. |
| Caps | Dropdown | `All Points` | None, Start/End Only, All Points (default) or Middle Only. |
| Start Width | Float | `0.05` | Width at the start. |
| End Width | Float | `0.01` | Width at the end. |

<details>
<summary>+11 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Circle Segments | Integer | `16` | Segments of the round joints. |
| Color Select | Dropdown | `Use Solid` | Use Solid or Use Gradient. |
| Gradient | Gradient | `—` | Color gradient. |
| Low | Integer | `1` | First gradient color used. Default 1. |
| High | Integer | `5` | Last gradient color used. Default 5. |
| Red | Float | `1.0` | Color for the solid. |
| Green | Float | `1.0` | Color for the solid. |
| Blue | Float | `1.0` | Color for the solid. |
| Alpha | Float | `1.0` | Color for the solid. |
| Input | Image | `—` | Image that the result is drawn onto. |
| Data | ScriptVal | `—` | Data to process. |

</details>

<details>
<summary>Read the full description</summary>

TaperedShape builds one shape segment between each pair of path points. The taper factor is 0 before Taper Start (default 0), 1 after Taper End (default 1) and linear between. The radius is Start Width (default 0.05) at factor 0 and End Width (default 0.01) at factor 1.

Caps adds circles with Circle Segments sides (default 16): None, Start/End Only, All Points (default) or Middle Only. Color Select uses one solid color (default) or a Gradient between Low and High (default 1 and 5). The path is drawn into a copy of the Input image.

The Image output holds the drawing. The Shape output exists on the node, but the code does not write to it. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="tapered-line-from-a-spline" label="Tapered line from a spline" default>

```
vScriptValFromSpline.Output -> vScriptValTaperedShape.ArrayA
vScriptValTaperedShape.Image -> MediaOut1.Input
```

</TabItem>
<TabItem value="draw-over-a-background" label="Draw over a background">

```
Background.Output -> vScriptValTaperedShape.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="../Utility/vScriptValSubDividePath">vScriptValSubDividePath</a>
  <a className="node-chip" href="../Shapes/vScriptValTangentVectorItem">vScriptValTangentVectorItem</a>
  <a className="node-chip" href="./vScriptValRenderSweepProfile">vScriptValRenderSweepProfile</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
