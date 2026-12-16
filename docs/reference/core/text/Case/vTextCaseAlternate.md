---
sidebar_position: 1
title: vTextCaseAlternate
description: "Alternates the case of a Fusion Text object."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vTextCaseAlternate

Alternates the case of a Fusion Text object.

<div className="node-badge-row">
  <span className="node-badge">Core / Text</span>
  <span className="node-badge">Text</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/text/vTextCaseAlternate.png" alt="vTextCaseAlternate node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Text | Text | `—` | Text to convert. Every 2nd letter becomes uppercase. |
| Show Input | Integer | `0.0` | Reveals the wire for the Text connection in the Flow view. |

<details>
<summary>Read the full description</summary>

A Text based input of "hello world!" would be converted to "hElLo wOrLd!" where every 2nd letter is formatted as a capital letter.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vTextCaseInvert">vTextCaseInvert</a>
  <a className="node-chip" href="./vTextCaseLower">vTextCaseLower</a>
  <a className="node-chip" href="./vTextCaseRandom">vTextCaseRandom</a>
  <a className="node-chip" href="./vTextCaseSentence">vTextCaseSentence</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
