---
sidebar_position: 19
title: vScriptValGenerateSpirals
description: "Generate points on one of seven spirals, Archimedean, Atom, Cornu, Galilean, Hyperbolic, Logarithmic or Lituus."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValGenerateSpirals

Generate points on one of seven spirals, Archimedean, Atom, Cornu, Galilean, Hyperbolic, Logarithmic or Lituus.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValGenerateSpirals.png" alt="vScriptValGenerateSpirals node" />
</div>

vScriptValGenerateSpirals has no input and outputs an array of XYZ points on the spiral chosen by Spiral Type. The Growth coefficient, Expansion factor, Max angle and Step size controls change meaning with the type, and only the ones the type uses are shown.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Spiral Type | Dropdown | `Logarithmic Spiral` | Chooses the spiral formula. Changing it shows the controls the type uses and resets Scale Factor and Rotation. Default Logarithmic Spiral. |
| Shape Mode | Dropdown | `line` | Hidden control. It is read by the node but has no effect on the output. |
| Growth coefficient | Float | `0.04` | Growth coefficient. Constant a in the Archimedean, Logarithmic and Atom spirals, and the end of the t range in the Cornu spiral. Default 0.04. |
| Expansion factor | Float | `0.22` | Expansion factor. Constant b in the Archimedean and Logarithmic spirals, and 10 times it is the number of integration steps in the Cornu spiral. Default 0.22. |
| Max angle | Integer | `6` | Max angle in units of pi. The angle runs up to this value times pi. Not used by the Cornu spiral. Default 6. |

<details>
<summary>+3 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Step size | Float | `1` | Angle step for most spirals. For Atom and Cornu, 10 times it is the number of points. Minimum 0.01, default 1. |
| Rotation | Float | `0` | Angle the spiral is turned around the Z axis, in degrees. Default 0. |
| Scale Factor | Float | `0.1` | Multiplier applied to the finished positions. Minimum 0, default 0.1. |

</details>

<details>
<summary>Read the full description</summary>

For Archimedean, Galilean, Hyperbolic, Logarithmic and Lituus the angle theta runs from Step size to Max angle * pi in steps of Step size. The radius is a + b * theta (Archimedean), theta^1.5 (Galilean), 1 / theta (Hyperbolic), a * e^(b * theta) (Logarithmic) or 1 / sqrt(theta) (Lituus), with a = Growth coefficient and b = Expansion factor. X and Y are rotated by Rotation (degrees) and multiplied by Scale Factor.

These five types write Z = theta * 0.05 * Scale Factor, so the spiral rises. Logarithmic writes three points per step (previous, midpoint, current), starting at the origin; with the defaults it outputs 54 points. Atom (r = a * sqrt(theta)) and Cornu (Euler spiral) write 10 * Step size + 1 points with Z = 0. Changing Spiral Type resets Scale Factor to 0.1 and Rotation to 0.

</details>

## Example Connections

<Tabs>
<TabItem value="draw-the-spiral" label="Draw the spiral" default>

```
vScriptValGenerateSpirals.Output -> vScriptValCameraProjection.ArrayA
vScriptValCameraProjection.Output -> vScriptValShapeRender.ArrayPoint
Background.Output -> vScriptValShapeRender.Input
```

</TabItem>
<TabItem value="offset-the-spiral-before-drawing" label="Offset the spiral before drawing">

```
vScriptValGenerateSpirals.Output -> vScriptValTranslate.ArrayA
vScriptValTranslate.Output -> vScriptValCameraProjection.ArrayA
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValLogarithmicSpiral">vScriptValLogarithmicSpiral</a>
  <a className="node-chip" href="./vScriptValCircularPoints">vScriptValCircularPoints</a>
  <a className="node-chip" href="./vScriptValHelix">vScriptValHelix</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
