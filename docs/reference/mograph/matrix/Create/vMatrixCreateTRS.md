---
sidebar_position: 1
title: vMatrixCreateTRS
description: "Creates a 4x4 matrix from translation, rotation and scale controls."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vMatrixCreateTRS

Creates a 4x4 matrix from translation, rotation and scale controls.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / Matrix</span>
  <span className="node-badge">Matrix</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/matrix/vMatrixCreateTRS.png" alt="vMatrixCreateTRS node" />
</div>

Builds a transform matrix as text from X, Y, Z offsets, rotation in degrees with a chosen order, and a scale that can be locked.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| X Offset | Float | `—` | Offset along X. Slider -100 to 100. |
| Y Offset | Float | `—` | Offset along Y. Slider -100 to 100. |
| Z Offset | Float | `0.0` | Offset along Z. Slider -100 to 100, default 0. |
| Rotation Order | Dropdown | ` XYZ ` | Order in which the rotations are combined: XYZ (default), XZY, YXZ, YZX, ZXY or ZYX. |
| X Rotation | Float | `—` | Rotation about X in degrees. |

<details>
<summary>+9 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Y Rotation | Float | `—` | Rotation about Y in degrees. |
| Z Rotation | Float | `—` | Rotation about Z in degrees. |
| Lock X/Y/Z | Integer | `1` | Uses X Scale for all three axes when on. Default on. |
| X Scale | Float | `1.0` | Scale in X. Default 1. |
| Y Scale | Float | `1.0` | Scale in Y when Lock X/Y/Z is off. Default 1. |
| Z Scale | Float | `1.0` | Scale in Z when Lock X/Y/Z is off. Default 1. |
| Show Translation Input | Integer | `0.0` | Shows or hides the translation connection points. Default off. |
| Show Rotation Input | Integer | `0.0` | Shows or hides the rotation connection points. Default off. |
| Show Scale Input | Integer | `0.0` | Shows or hides the scale connection points. Default off. |

</details>

<details>
<summary>Read the full description</summary>

MatrixCreateTRS multiplies a translation matrix, a rotation matrix and a scale matrix, in that order, and writes the 4x4 result as text. Translation sits in the last row. Rotations are in degrees about X, Y and Z, combined in the order set by Rotation Order: XYZ (default), XZY, YXZ, YZX, ZXY or ZYX.

Lock X/Y/Z (default on) uses X Scale for all three axes. With it off, X, Y and Z Scale are used separately. Scale defaults to 1.

Show Translation, Rotation and Scale Input make the matching controls connectable. The output feeds matrix nodes such as MatrixToMOVE or tools that read a Matrix input.

</details>

## Example Connections

<Tabs>
<TabItem value="export-a-built-matrix" label="Export a built matrix" default>

```
vMatrixCreateTRS.Output -> vMatrixToMOVE.Matrix1
```

</TabItem>
<TabItem value="export-one-matrix" label="Export one matrix">

```
vMatrixCreateTRS.Output -> vMatrixToMOVE.Matrix1
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="../IO/vMatrixToMOVE">vMatrixToMOVE</a>
  <a className="node-chip" href="../IO/vMatrixFromMOVE">vMatrixFromMOVE</a>
  <a className="node-chip" href="../../array/Utility/vArrayMergeOBJ">vArrayMergeOBJ</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
