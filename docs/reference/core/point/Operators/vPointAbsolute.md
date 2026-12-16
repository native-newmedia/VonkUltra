---
sidebar_position: 1
title: vPointAbsolute
description: "Returns a Fusion Point object with an absolute value."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vPointAbsolute

Returns a Fusion Point object with an absolute value.

<div className="node-badge-row">
  <span className="node-badge">Core / Point</span>
  <span className="node-badge">Point</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/point/vPointAbsolute.png" alt="vPointAbsolute node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Point | Point | `—` | Point operand. Output has the sign removed from any negative X/Y value. |
| Show Input | Integer | `1.0` | Reveals the wire for the Point connection in the Flow view. |

<details>
<summary>Read the full description</summary>

This will remove a negative sign from any point value that is below 0.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vPointAdd">vPointAdd</a>
  <a className="node-chip" href="./vPointClamp">vPointClamp</a>
  <a className="node-chip" href="./vPointDivide">vPointDivide</a>
  <a className="node-chip" href="./vPointMix">vPointMix</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
