---
sidebar_position: 7
title: vScriptValCubicBezier
description: "Create a smoothed path through control points typed in as values, using cubic Bezier segments with a tension control."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValCubicBezier

Create a smoothed path through control points typed in as values, using cubic Bezier segments with a tension control.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValCubicBezier.png" alt="vScriptValCubicBezier node" />
</div>

vScriptValCubicBezier has no input and outputs an array of points on a curve built from up to eight control points typed into its value controls. Path Tension and Path Subdivisions shape the curve.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Array Length | Integer | `6` | Number of value controls that are read. Range 2 to 24, default 6. Rounded down to a multiple of 3, so use 3 or more. |
| Pack To: | Dropdown | ` X Y Z` | Hidden control. Chooses X Y or X Y Z control points. Default X Y Z. |
| Path Tension | Float | `0` | Length of the handles on each segment. 0 gives straight segments. Default 0. |
| Path Subdivisions | Float | `20` | Number of steps in each curve segment, which gives this value plus one points per segment. Minimum 1, default 20. |
| Curve Mode: | Dropdown | `Bezier` | Hidden control. Bezier uses the tension handles, BSpline uses averaged handles. Default Bezier. |

<details>
<summary>+3 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| [ N ] | Float | `0` | Value N of the control point list. Slider -1 to 1, default 0. Only the first Array Length values are read. Up to 24. |
| Reverse Array | Integer | `0.0` | Reverses the order of the control points. Default off. |
| Show Input | Integer | `1.0` | Shows or hides a connection point on the Array Length control. Default on. |

</details>

<details>
<summary>Read the full description</summary>

The node reads Array Length values from the controls [ 1 ] to [ 24 ] and groups them into control points of three values (X, Y, Z). Array Length is rounded down to a multiple of 3, so the default of 6 gives two points and at least 3 is needed. All values default to 0. Pack To is hidden and set to X Y Z. Reverse Array reverses the order of the control points.

With two control points the output is a straight line of Path Subdivisions + 1 points. With three or more, segments run from control point 2 to 3, then 3 to 4 and so on, so the first control point is not on the curve. Each segment is a cubic Bezier with Path Subdivisions + 1 points. With the default Path Tension of 0 the handles sit on the end points, so the curve is made of straight lines. The hidden Curve Mode can switch to BSpline.

</details>

## Example Connections

<Tabs>
<TabItem value="draw-the-curve" label="Draw the curve" default>

```
vScriptValCubicBezier.Output -> vScriptValCameraProjection.ArrayA
vScriptValCameraProjection.Output -> vScriptValShapeRender.ArrayPoint
Background.Output -> vScriptValShapeRender.Input
```

</TabItem>
<TabItem value="offset-the-curve-before-drawing" label="Offset the curve before drawing">

```
vScriptValCubicBezier.Output -> vScriptValTranslate.ArrayA
vScriptValTranslate.Output -> vScriptValCameraProjection.ArrayA
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValList">vScriptValList</a>
  <a className="node-chip" href="./vScriptValFromSpline">vScriptValFromSpline</a>
  <a className="node-chip" href="../Modify/vScriptValResamplePath">vScriptValResamplePath</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
