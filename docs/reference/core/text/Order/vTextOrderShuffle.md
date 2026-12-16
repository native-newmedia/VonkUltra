---
sidebar_position: 2
title: vTextOrderShuffle
description: "Shuffles the order of a Fusion Text object."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vTextOrderShuffle

Shuffles the order of a Fusion Text object.

<div className="node-badge-row">
  <span className="node-badge">Core / Text</span>
  <span className="node-badge">Text</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/text/vTextOrderShuffle.png" alt="vTextOrderShuffle node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Text | Text | `—` | The text whose characters get randomly shuffled (Fisher–Yates). |
| Show Input | Integer | `0.0` | Reveals the wire for the Text connection in the Flow view. |

<details>
<summary>Read the full description</summary>

The "Text" field contents will be output with a randomized order.

This is done using an approach known as a [Fisher--Yates](https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle) shuffle. If you typed in "Hello Shuffle World!" the output would be "Wdool uhSffod rlHoe!".

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vTextOrderReverse">vTextOrderReverse</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
