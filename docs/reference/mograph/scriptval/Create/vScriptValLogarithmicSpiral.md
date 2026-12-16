---
sidebar_position: 31
title: vScriptValLogarithmicSpiral
description: "Generate a logarithmic spiral as segment points or polygon points, with growth, expansion, angle range and step controls."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValLogarithmicSpiral

Generate a logarithmic spiral as segment points or polygon points, with growth, expansion, angle range and step controls.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValLogarithmicSpiral.png" alt="vScriptValLogarithmicSpiral node" />
</div>

vScriptValLogarithmicSpiral has no input and outputs an array of XYZ points on a spiral r = a * e^(b * theta) that rises slowly along Z. Mode chooses between segment triplets and polygon pairs.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Mode | Dropdown | `Spiral` | Spiral writes three points per step. Polygon writes two points per step, offset sideways from the curve. Default Spiral. |
| Growth coefficient | Float | `0.04` | Growth coefficient a in r = a * e^(b * theta). Minimum 0.01, default 0.04. |
| Expansion factor | Float | `0.22` | Expansion factor b in r = a * e^(b * theta). Minimum 0.01, default 0.22. |
| Max angle | Integer | `6` | Largest angle in units of pi. Minimum 1, default 6. |
| Step size | Float | `1.23` | Angle step in radians. Minimum 0.1, default 1.23. |

<details>
<summary>+2 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Rotation | Float | `0` | Angle the spiral is turned around the Z axis, in degrees. Default 0. |
| Scale Factor | Float | `1` | Hidden control. It is read by the node but has no effect on the output. Default 1. |

</details>

<details>
<summary>Read the full description</summary>

Theta runs from Step Size to Max Angle * pi in steps of Step Size. The radius is r = Growth Coefficient * e^(Expansion Factor * theta), X = r * cos theta, Y = r * sin theta and Z = theta * 0.05, a fixed rise per radian. X and Y are rotated around Z by Rotation, in degrees.

Spiral mode writes three points per step: the previous point, the midpoint and the current point, starting at the origin. With the defaults (Growth Coefficient 0.04, Expansion Factor 0.22, Max Angle 6, Step Size 1.23) it outputs 45 points. Polygon mode writes two points per step: the current point moved by 0.05 along (sin theta, -cos theta), and the previous point. The hidden Scale Factor is read and not used.

</details>

## Example Connections

<Tabs>
<TabItem value="draw-the-spiral" label="Draw the spiral" default>

```
vScriptValLogarithmicSpiral.Output -> vScriptValCameraProjection.ArrayA
vScriptValCameraProjection.Output -> vScriptValShapeRender.ArrayPoint
Background.Output -> vScriptValShapeRender.Input
```

</TabItem>
<TabItem value="offset-the-spiral-before-drawing" label="Offset the spiral before drawing">

```
vScriptValLogarithmicSpiral.Output -> vScriptValTranslate.ArrayA
vScriptValTranslate.Output -> vScriptValCameraProjection.ArrayA
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValGenerateSpirals">vScriptValGenerateSpirals</a>
  <a className="node-chip" href="./vScriptValCircularPoints">vScriptValCircularPoints</a>
  <a className="node-chip" href="./vScriptValHelix">vScriptValHelix</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
