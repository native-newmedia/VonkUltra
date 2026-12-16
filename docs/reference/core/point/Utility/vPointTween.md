---
sidebar_position: 4
title: vPointTween
description: "Performs linear interpolation between two Fusion Point objects."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vPointTween

Performs linear interpolation between two Fusion Point objects.

<div className="node-badge-row">
  <span className="node-badge">Core / Point</span>
  <span className="node-badge">Point</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/point/vPointTween.png" alt="vPointTween node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Point1 | Point | `—` | Point output when Weight is 0. |
| Point2 | Point | `—` | Point output when Weight is 1. |
| Weight | Float | `0` | Interpolation factor between Point1 (0) and Point2 (1). This is the only control that drives the output. |
| START AT FRAME | Integer | `0` | Stored on the node. Process() does not read it. |
| Ease Function | Dropdown | `ExpoInOut` | Stored on the node. Process() does not read it. |

<details>
<summary>+6 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Custom BackOut Strength | Float | `1` | Stored on the node. Process() does not read it. |
| DURATION | Integer | `50` | Stored on the node. Process() does not read it. |
| SPEED | Float | `1` | Stored on the node. Process() does not read it. |
| Activate BACK TO | Integer | `0.0` | Stored on the node. Process() does not read it. |
| BACK TO DELAY TIME | Integer | `20` | Stored on the node. Process() does not read it. |
| Show Input | Integer | `1.0` | Reveals the wires for the Point1/Point2 connections in the Flow view. |

</details>



## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vPointAngle">vPointAngle</a>
  <a className="node-chip" href="./vPointDelay">vPointDelay</a>
  <a className="node-chip" href="./vPointLength">vPointLength</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
