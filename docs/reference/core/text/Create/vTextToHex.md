---
sidebar_position: 16
title: vTextToHex
description: "Converts a string into Base16 Hex encoded text."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vTextToHex

Converts a string into Base16 Hex encoded text.

<div className="node-badge-row">
  <span className="node-badge">Core / Text</span>
  <span className="node-badge">Text</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/text/vTextToHex.png" alt="vTextToHex node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | Text | `—` | The text to encode as Base16 (hex). |
| Separator | Text | `—` | Character(s) placed between each hex byte group in the output (e.g. a space or dash). |
| Remove Non-Printable Characters | Integer | `1.0` | Removes ASCII control characters (except tab, line feed and carriage return) and every character from byte 127 up from Input before encoding. |
| Show Input | Integer | `1.0` | Reveals the wire for the Input connection in the Flow view. |

<details>
<summary>Read the full description</summary>

The "Separator" text field allows you to enter a value like a space, a tab, a dash, a semicolon, or other character you want to use between the Base16 encoded output number groups. The "Remove Non-Printable Characters" control will automatically remove any ASCII characters that are control characters.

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
