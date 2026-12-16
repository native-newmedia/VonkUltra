---
sidebar_position: 11
title: vScriptValSubDividePath
description: "Smooths a path by adding points between the originals."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValSubDividePath

Smooths a path by adding points between the originals.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValSubDividePath.png" alt="vScriptValSubDividePath node" />
</div>

Subdivides a point path with None, Catmull-Rom (default), Arc Length, Cardinal Spline or Cardinal Interp.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Subdivisions | Integer | `1` | Division level. Default 1, slider to 80. |
| Interpolation | Dropdown | `Catmull-Rom` | None, Catmull-Rom (default), Arc Length, Cardinal Spline or Cardinal Interp. |
| Tension | Float | `0.0` | Used by the Cardinal modes. Slider -10 to 10, default 0. |
| Input | ScriptVal | `—` | Data to process. |

<details>
<summary>Read the full description</summary>

SubDividePath takes a list of points that form a path and returns a smoother path with more points. Interpolation chooses the method. Subdivisions (default 1, slider to 80) sets how finely the path is divided.

Tension (default 0, slider -10 to 10) is used only by Cardinal Spline and Cardinal Interp. None leaves the points as they are and returns them as X, Y, Z points.

A path of fewer than 2 points is returned as it is, converted to X, Y, Z points. Y and Z are filled with 0 when the input has only X. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="smooth-a-polyline" label="Smooth a polyline" default>

```
vScriptValFromPolyline.Output -> vScriptValSubDividePath.ArrayA
vScriptValSubDividePath.Output -> vScriptValShapeRender.ArrayPoint
```

</TabItem>
<TabItem value="smooth-a-spline-path" label="Smooth a spline path">

```
vScriptValFromSpline.Output -> vScriptValSubDividePath.ArrayA
vScriptValSubDividePath.Output -> vScriptValCameraProjection.ArrayA
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="../Create/vScriptValFromPolyline">vScriptValFromPolyline</a>
  <a className="node-chip" href="../Create/vScriptValFromSpline">vScriptValFromSpline</a>
  <a className="node-chip" href="./vScriptValReducePoints">vScriptValReducePoints</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
