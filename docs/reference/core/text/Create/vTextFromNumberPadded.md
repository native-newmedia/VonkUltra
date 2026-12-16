---
sidebar_position: 15
title: vTextFromNumberPadded
description: "Converts a number to a leading zero padded text."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vTextFromNumberPadded

Converts a number to a leading zero padded text.

<div className="node-badge-row">
  <span className="node-badge">Core / Text</span>
  <span className="node-badge">Text</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/text/vTextFromNumberPadded.png" alt="vTextFromNumberPadded node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Number | Float | `0` | The numeric value to convert to text. |
| Padding | Integer | `1` | Minimum digit count. Zero-pads the output string (e.g. 3 → "007"). |
| Show Input | Integer | `1.0` | Reveals the wire for the Number connection in the Flow view. |

<details>
<summary>Read the full description</summary>

This node is excellent for creating fixed length numbers thanks to the built-in "Padding" control.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vTextCreate">vTextCreate</a>
  <a className="node-chip" href="./vTextCreateArch">vTextCreateArch</a>
  <a className="node-chip" href="./vTextCreateBrowse">vTextCreateBrowse</a>
  <a className="node-chip" href="./vTextCreateMultiline">vTextCreateMultiline</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
