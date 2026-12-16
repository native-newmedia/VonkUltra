---
sidebar_position: 43
title: vJSONPointsOnRectangle
description: "Generate outline points for a rectangle with rounded corners, written as pairs of points for each line segment."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vJSONPointsOnRectangle

Generate outline points for a rectangle with rounded corners, written as pairs of points for each line segment.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / JSON</span>
  <span className="node-badge">JSON</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/json/vJSONPointsOnRectangle.png" alt="vJSONPointsOnRectangle node" />
</div>

vJSONPointsOnRectangle has no input and outputs an array of XY points along the outline of a rectangle in the Z = 0 plane. Width, Height and Border Radius set the shape, and Segments sets the points per corner.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Segments | Integer | `24` | Number of points in each rounded corner. Range 1 to 100, default 24. |
| Width | Float | `0.5` | Width of the rectangle, used as an absolute value. Default 0.5. |
| Height | Float | `0.5` | Height of the rectangle, used as an absolute value. Default 0.5. |
| Border Radius | Float | `0.5` | Corner radius as a fraction of half the shorter side. 0 gives sharp corners and 1 gives a fully rounded short side. Default 0.5. |
| Line Strip | Integer | `0.0` | Hidden control. When on, every pair of neighboring points is written as two points. Default off. |

<details>
<summary>+5 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Loop | Integer | `0.0` | Hidden control. When on, the first point is added at the end of the outline. Default off. |
| TopLeft Corner  | Integer | `1.0` | Hidden control. When on, this corner is an arc of Segments points, when off one sharp corner point. Default on. |
| TopRight Corner  | Integer | `1.0` | Hidden control. When on, this corner is an arc of Segments points, when off one sharp corner point. Default on. |
| BottomLeft Corner  | Integer | `1.0` | Hidden control. When on, this corner is an arc of Segments points, when off one sharp corner point. Default on. |
| BottomRight Corner  | Integer | `1.0` | Hidden control. When on, this corner is an arc of Segments points, when off one sharp corner point. Default on. |

</details>

<details>
<summary>Read the full description</summary>

The corner radius is Border Radius * min(Width, Height) / 2, so 0 gives sharp corners and 1 rounds the shorter side fully. Each rounded corner contributes Segments points along a quarter circle. Straight edges are not sampled, they appear as the jump between the end of one arc and the start of the next. Width and Height are absolute values and the rectangle is centered on the origin.

The four corner checkboxes (default on) are hidden. A corner that is off gives one sharp corner point instead of an arc. Loop (default off) adds the first point at the end. Line Strip (default off) writes every pair of neighboring points as two points, so each point appears twice. With the defaults (Segments 24) the output has 96 points.

</details>

## Example Connections

<Tabs>
<TabItem value="draw-the-rectangle" label="Draw the rectangle" default>

```
vJSONPointsOnRectangle.Output -> vJSONCameraProjection.ArrayA
vJSONCameraProjection.Output -> vJSONShapeRender.ArrayPoint
Background.Output -> vJSONShapeRender.Input
```

</TabItem>
<TabItem value="offset-the-rectangle-before-drawing" label="Offset the rectangle before drawing">

```
vJSONPointsOnRectangle.Output -> vJSONTranslate.ArrayA
vJSONTranslate.Output -> vJSONCameraProjection.ArrayA
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vJSONSuperellipse">vJSONSuperellipse</a>
  <a className="node-chip" href="./vJSONPointsOnCircle">vJSONPointsOnCircle</a>
  <a className="node-chip" href="./vJSONPointsOnHexagon">vJSONPointsOnHexagon</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
