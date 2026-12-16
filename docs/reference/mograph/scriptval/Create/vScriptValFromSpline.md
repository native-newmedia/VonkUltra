---
sidebar_position: 15
title: vScriptValFromSpline
description: "Sample a mask spline into points, either evenly in curve parameter or evenly in distance."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValFromSpline

Sample a mask spline into points, either evenly in curve parameter or evenly in distance.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValFromSpline.png" alt="vScriptValFromSpline node" />
</div>

vScriptValFromSpline reads the Bezier spline of a connected mask when Load Spline (Current Frame) is pressed, stores it in the node, and outputs an array of XYZ points sampled along it. Mode chooses between uniform parameter spacing and equal distance spacing.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Spline Input | Mask | `—` | Mask tool whose Bezier spline is read by the Load Spline button. |
| Spline Data | Text | `—` | Hidden control. Stores the spline that was loaded from the mask. |
| Source Width | Float | `0` | Hidden control. Composition frame width stored when the spline is loaded. |
| Source Height | Float | `0` | Hidden control. Composition frame height stored when the spline is loaded. |
| Source Aspect X | Float | `1` | Hidden control. Composition pixel aspect X stored when the spline is loaded. Default 1. |

<details>
<summary>+11 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Source Aspect Y | Float | `1` | Hidden control. Composition pixel aspect Y stored when the spline is loaded. Default 1. |
| Load Spline (Current Frame) | Float | `—` | Button that copies the spline of the connected mask at the current frame into the node. |
| Point Data | ScriptVal | `—` | Hidden control. JSON list of points that is used when no spline is stored. |
| Number of Samples | Integer | `100` | Hidden control. Number of points sampled. Minimum 2, default 100. |
| Mode (0=Uniform,1=Distance) | Integer | `0` | 0 samples evenly in curve parameter, 1 samples evenly by arc length. Range 0 to 1, default 0. |
| Flip X | Integer | `1` | Hidden control. Negates X. Default on. |
| Flip Y | Integer | `1` | Hidden control. Negates Y. Default on. |
| Auto Width (Aspect) | Integer | `0` | Hidden control. Multiplies X by the frame aspect ratio. Default off. |
| Auto Height (Aspect) | Integer | `1` | Hidden control. Multiplies Y by the frame height over width ratio. Default on. |
| Width Scale | Float | `2` | Hidden control. X is multiplied by this value. Default 2. |
| Height Scale | Float | `2` | Hidden control. Y is multiplied by this value. Default 2. |

</details>

<details>
<summary>Read the full description</summary>

Load Spline (Current Frame) copies the Bezier polyline of the tool connected to Spline Input, at the current time, into the hidden Spline Data control, with the frame size and pixel aspect. The node samples this stored copy, so a mask change is picked up only when the button is pressed again.

Each segment is a cubic Bezier made from its two points and their handles. In Uniform mode (0) the samples are spaced evenly in curve parameter. In Distance mode (1) they are spaced evenly by arc length. Number of Samples (hidden, default 100) sets the count. All points have Z = 0.

Then Flip X and Flip Y negate the values, X is multiplied by Width Scale (and by the frame aspect when Auto Width is on), and Y by the frame height over width ratio when Auto Height is on and by Height Scale. Both scales default to 2. If no spline is stored, the hidden JSON Point Data list is used instead.

</details>

## Example Connections

<Tabs>
<TabItem value="sample-a-mask-spline-and-draw-it" label="Sample a mask spline and draw it" default>

```
Polygon.Mask -> vScriptValFromSpline.SplineInput
vScriptValFromSpline.Output -> vScriptValCameraProjection.ArrayA
vScriptValCameraProjection.Output -> vScriptValShapeRender.ArrayPoint
Background.Output -> vScriptValShapeRender.Input
```

</TabItem>
<TabItem value="offset-the-points-before-drawing" label="Offset the points before drawing">

```
Polygon.Mask -> vScriptValFromSpline.SplineInput
vScriptValFromSpline.Output -> vScriptValTranslate.ArrayA
vScriptValTranslate.Output -> vScriptValCameraProjection.ArrayA
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValFromPolyline">vScriptValFromPolyline</a>
  <a className="node-chip" href="./vScriptValCubicBezier">vScriptValCubicBezier</a>
  <a className="node-chip" href="../Modify/vScriptValResamplePath">vScriptValResamplePath</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
