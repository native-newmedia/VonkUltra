---
sidebar_position: 22
title: vNumberStep
description: "Generates a step function by comparing two values."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vNumberStep

Generates a step function by comparing two values.

<div className="node-badge-row">
  <span className="node-badge">Core / Number</span>
  <span className="node-badge">Number</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/number/vNumberStep.png" alt="vNumberStep node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Edge | Float | `0` | Threshold value. |
| Number | Float | `0` | Value to compare against Edge. Output is 1 if Number is above Edge and 0 if it is below. At exactly Edge the step helper returns nil, so no valid number is produced. |
| Show Input | Integer | `1.0` | Reveals the wire for the Number connection in the Flow view. |



## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vNumberAbsolute">vNumberAbsolute</a>
  <a className="node-chip" href="./vNumberAdd">vNumberAdd</a>
  <a className="node-chip" href="./vNumberCeil">vNumberCeil</a>
  <a className="node-chip" href="./vNumberClamp">vNumberClamp</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
