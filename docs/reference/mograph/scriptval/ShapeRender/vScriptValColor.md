---
sidebar_position: 3
title: vScriptValColor
description: "Assigns a color to every point from a gradient, by index, position, distance or pattern."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValColor

Assigns a color to every point from a gradient, by index, position, distance or pattern.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValColor.png" alt="vScriptValColor node" />
</div>

Reads a point list and outputs one color per point as a ScriptVal table. Default uses one solid color; Custom colors from the gradient with one of five Color By modes.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Color | Dropdown | `Default` | Default or Custom coloring. |
| Color By: | Dropdown | `Index` | Index, range mapping, spatial position, or a custom function. |
| ReferenceCenter | Point | `—` | Reference point for the spatial mode. |
| Max Color Distance | Float | `0.0` | Distance at which the spatial mapping ends. |
| Offset | Float | `0.0` | Shifts the gradient position. |

<details>
<summary>+15 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Scale | Float | `1` | Scales the gradient position. |
| Power | Float | `1.0` | Curve of the gradient position. |
| Repetitions | Integer | `1.0` | Number of times the gradient repeats. |
| Blend | Float | `0.0` | Blends between neighbouring colors. |
| Patterns | Text | `—` | Pattern text for the custom mapping. |
| Gradient | Gradient | `—` | Color gradient. |
| Low | Integer | `0` | First gradient color used. Default 0. |
| High | Integer | `50` | Last gradient color used. Default 50. |
| Subdiv Color Range | Integer | `0` | Number of subdivisions of the color range. |
| Update UI Range | Float | `—` | Button that refreshes Low and High from the gradient. |
| Red | Float | `1.0` | Color for the custom. |
| Green | Float | `0.9` | Color for the custom. |
| Blue | Float | `0.6` | Color for the custom. |
| Alpha | Float | `1.0` | Color for the custom. |
| Point | ScriptVal | `—` | Points to color. |

</details>

<details>
<summary>Read the full description</summary>

Color outputs a table with one &#123;R, G, B, A&#125; entry per input point. With Color set to Default (the default), every point gets the solid color of the Red, Green, Blue and Alpha controls. With Custom, the colors come from the Gradient.

The Gradient range Low to High (default 0 to 50) is split into steps, Subdiv Color Range steps each. Color By picks the entry: Index cycles through the colors, Color mapping by range uses Repetitions, Offset, Scale, Power and Blend, spatial position maps X, Distance-Based maps the distance from ReferenceCenter (default 0.5, 0.5) with Max Color Distance, and Cycling uses the Patterns list, default &#123; 1, 2, 2, 3 &#125;.

Update UI Range refreshes the Low and High limits from the gradient. Connect the output to the color input of a render node. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="color-points-by-distance" label="Color points by distance" default>

```
vScriptValPointsOnGrid.Output -> vScriptValColor.ArrayPoint
vScriptValColor.OutputShapeData -> vScriptValShapeRender.ArrayShape
```

</TabItem>
<TabItem value="color-after-projection" label="Color after projection">

```
vScriptValCameraProjection.Output -> vScriptValColor.ArrayPoint
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValShapeRender">vScriptValShapeRender</a>
  <a className="node-chip" href="../Shapes/vScriptValCustom2DShapes">vScriptValCustom2DShapes</a>
  <a className="node-chip" href="../Create/vScriptValPointsOnGrid">vScriptValPointsOnGrid</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
