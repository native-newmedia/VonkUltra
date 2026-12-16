---
sidebar_position: 14
title: vNumberModulus
description: "Returns the remainder of the division of x by y that rounds the quotient towards zero."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vNumberModulus

Returns the remainder of the division of x by y that rounds the quotient towards zero.

<div className="node-badge-row">
  <span className="node-badge">Core / Number</span>
  <span className="node-badge">Number</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/number/vNumberModulus.png" alt="vNumberModulus node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Dividend | Float | `0` | Value to divide. |
| Divisor | Float | `0` | Value to divide by. Output is the remainder of Dividend ÷ Divisor. |
| Show Input | Integer | `0.0` | Reveals the wires for the Dividend/Divisor connections in the Flow view. |

<details>
<summary>Read the full description</summary>

If a vNumberCompReqTime or vNumberCompCurrentTime node is piped into the "Dividend" input connection, you can use the modulus operator to create a looping number range with the Divisor control. For example, a Divisor value of 10 will cause the output from modulus to cycle from 0-9 in loops 5 times as the playhead advances through a render start/end frame range of 0 - 50.

</details>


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
