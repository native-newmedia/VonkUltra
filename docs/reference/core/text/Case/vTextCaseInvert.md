---
sidebar_position: 2
title: vTextCaseInvert
description: "Inverts the case of a Fusion Text object."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vTextCaseInvert

Inverts the case of a Fusion Text object.

<div className="node-badge-row">
  <span className="node-badge">Core / Text</span>
  <span className="node-badge">Text</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/text/vTextCaseInvert.png" alt="vTextCaseInvert node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Text | Text | `—` | Text to convert. Uppercase and lowercase letters are swapped. |
| Show Input | Integer | `0.0` | Reveals the wire for the Text connection in the Flow view. |

<details>
<summary>Read the full description</summary>

A Text based input of "Hello World!" would be converted to "hELLO wORLD!".

Every uppercase letter in the output becomes lower case, and every lowercase letter becomes an uppercase letter.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vTextCaseAlternate">vTextCaseAlternate</a>
  <a className="node-chip" href="./vTextCaseLower">vTextCaseLower</a>
  <a className="node-chip" href="./vTextCaseRandom">vTextCaseRandom</a>
  <a className="node-chip" href="./vTextCaseSentence">vTextCaseSentence</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
