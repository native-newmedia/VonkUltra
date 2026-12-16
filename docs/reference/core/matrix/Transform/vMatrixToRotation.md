---
sidebar_position: 5
title: vMatrixToRotation
description: "Decomposes a rotation from a matrix into Euler angles."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vMatrixToRotation

Decomposes a rotation from a matrix into Euler angles.

<div className="node-badge-row">
  <span className="node-badge">Core / Matrix</span>
  <span className="node-badge">Matrix</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/matrix/vMatrixToRotation.png" alt="vMatrixToRotation node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | Text | `—` | 4×4 matrix to decompose. Output is its rotation as X/Y/Z Euler angle values. |
| X Rotation | Float | `—` | Displays the X rotation taken from the matrix. The value is also on the X Rotation output. |
| Y Rotation | Float | `—` | Displays the Y rotation taken from the matrix. The value is also on the Y Rotation output. |
| Z Rotation | Float | `—` | Displays the Z rotation taken from the matrix. The value is also on the Z Rotation output. |

<details>
<summary>Read the full description</summary>

This returns XYZ rotation values from a 4x4 vMatrix input.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vMatrixFromRotation">vMatrixFromRotation</a>
  <a className="node-chip" href="./vMatrixFromScale">vMatrixFromScale</a>
  <a className="node-chip" href="./vMatrixFromTranslation">vMatrixFromTranslation</a>
  <a className="node-chip" href="./vMatrixToEuler">vMatrixToEuler</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
