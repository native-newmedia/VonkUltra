---
sidebar_position: 2
title: vPointAdd
description: "Returns the sum of two Fusion Point objects."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vPointAdd

Returns the sum of two Fusion Point objects.

<div className="node-badge-row">
  <span className="node-badge">Core / Point</span>
  <span className="node-badge">Point</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/point/vPointAdd.png" alt="vPointAdd node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Point1 | Point | `—` | First point operand. |
| Point2 | Point | `—` | Second point operand. Its X/Y offset is added to Point1. |
| Show Input | Integer | `1.0` | Reveals the wires for the Point1/Point2 connections in the Flow view. |

<details>
<summary>Read the full description</summary>

This node can be used to apply a positive offset to the origin of the 1st point by the 2nd point's displacement distance.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vPointAbsolute">vPointAbsolute</a>
  <a className="node-chip" href="./vPointClamp">vPointClamp</a>
  <a className="node-chip" href="./vPointDivide">vPointDivide</a>
  <a className="node-chip" href="./vPointMix">vPointMix</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
