---
sidebar_position: 1
title: vPointAngle
description: "Measure the angle in degrees between two Fusion Point objects."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vPointAngle

Measure the angle in degrees between two Fusion Point objects.

<div className="node-badge-row">
  <span className="node-badge">Core / Point</span>
  <span className="node-badge">Point</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/point/vPointAngle.png" alt="vPointAngle node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Point1 | Point | `—` | First point. |
| Point2 | Point | `—` | Second point. Output is the angle in degrees of the direction from Point2 to Point1 (atan2 of the Y and X differences). |
| Show Input | Integer | `1.0` | Reveals the wires for the Point1/Point2 connections in the Flow view. |

<details>
<summary>Read the full description</summary>

The output from this node is a Number datatype that reports the angle between Point1 and Point2.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vPointDelay">vPointDelay</a>
  <a className="node-chip" href="./vPointLength">vPointLength</a>
  <a className="node-chip" href="./vPointTween">vPointTween</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
