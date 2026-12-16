---
sidebar_position: 5
title: vTextCaseSentence
description: "Converts the case of a Fusion Text object to sentence."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vTextCaseSentence

Converts the case of a Fusion Text object to sentence.

<div className="node-badge-row">
  <span className="node-badge">Core / Text</span>
  <span className="node-badge">Text</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/text/vTextCaseSentence.png" alt="vTextCaseSentence node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Text | Text | `—` | Text to convert. Capitalizes the first letter of each sentence. |
| Show Input | Integer | `0.0` | Reveals the wire for the Text connection in the Flow view. |

<details>
<summary>Read the full description</summary>

A Text based input of "hello world!" would be converted to "Hello world!" with the initial letter in each sentence having a capitalized letter.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vTextCaseAlternate">vTextCaseAlternate</a>
  <a className="node-chip" href="./vTextCaseInvert">vTextCaseInvert</a>
  <a className="node-chip" href="./vTextCaseLower">vTextCaseLower</a>
  <a className="node-chip" href="./vTextCaseRandom">vTextCaseRandom</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
