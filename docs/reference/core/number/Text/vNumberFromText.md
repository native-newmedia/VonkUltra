---
sidebar_position: 2
title: vNumberFromText
description: "Returns a number from a Fusion Text object."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vNumberFromText

Returns a number from a Fusion Text object.

<div className="node-badge-row">
  <span className="node-badge">Core / Number</span>
  <span className="node-badge">Number</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/number/vNumberFromText.png" alt="vNumberFromText node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Text | Text | `—` | The text string to convert. Its content must be numeric (e.g. "5"). |
| Show Input | Integer | `0.0` | Reveals the wire for the Text connection in the Flow view. |

<details>
<summary>Read the full description</summary>

This node converts an ASCII text based string that holds numerical content like "5" into an actual number data type that can have math operations performed on the value. This is a useful step if you need to connect a numerical value to an Inspector based attribute on another node.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vNumberFromCSV">vNumberFromCSV</a>
  <a className="node-chip" href="./vNumberXYZFromCSV">vNumberXYZFromCSV</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
