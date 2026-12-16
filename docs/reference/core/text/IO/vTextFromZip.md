---
sidebar_position: 5
title: vTextFromZip
description: "Reads a Text string from a zip archive."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vTextFromZip

Reads a Text string from a zip archive.

<div className="node-badge-row">
  <span className="node-badge">Core / Text</span>
  <span className="node-badge">Text</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/text/vTextFromZip.png" alt="vTextFromZip node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Zip File | Text | `—` | Path to the zip archive to read from. |
| Extract File | Text | `—` | Path, inside the zip archive, of the text resource to extract. |
| Show Input | Integer | `0.0` | Reveals the wires for the Zip File/Extract File connections in the Flow view. |

<details>
<summary>Read the full description</summary>

This node accesses a plain-text formatted resource that is stored inside a Zip archive using the Fusion v16+/Resolve v15+ based ZipIO library.

The "Zip File" field is used to define the filename of the zip archive. The "Extract File" field is used to define the resource that is stored inside the zip archive. Both attributes can be driven externally by a Text data type connection to the node.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vTextFromClipboard">vTextFromClipboard</a>
  <a className="node-chip" href="./vTextFromComp">vTextFromComp</a>
  <a className="node-chip" href="./vTextFromFile">vTextFromFile</a>
  <a className="node-chip" href="./vTextFromNet">vTextFromNet</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
