---
sidebar_position: 4
title: vScriptValToBinaryFile
description: "Writes a Fusion ScriptVal blob encoded object to a binary file."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValToBinaryFile

Writes a Fusion ScriptVal blob encoded object to a binary file.

<div className="node-badge-row">
  <span className="node-badge">Core / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/scriptval/vScriptValToBinaryFile.png" alt="vScriptValToBinaryFile node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| ScriptVal | DATATYPE | `—` | Base64-encoded ScriptVal blob to decode and write out as a binary file. |
| File | Text | `—` | Destination path for the saved file. |
| Show Input | Integer | `0.0` | Shows or hides the File connection in the Flow view. |

<details>
<summary>Read the full description</summary>

The binary file data is Base64 encoded and placed in a Lua table structure.

A sample output from this encoding process looks like: \&#123; Base64 = "SGVsbG8gV29ybGQh", Base64Size = 16, BinarySize = 12, Ext = ".txt", Filename = "Hello.txt" Source = "/Users/vfx/Desktop/Hello.txt", Type = "File", \&#125;

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValFromBinaryFile">vScriptValFromBinaryFile</a>
  <a className="node-chip" href="./vScriptValFromClipboard">vScriptValFromClipboard</a>
  <a className="node-chip" href="./vScriptValFromFile">vScriptValFromFile</a>
  <a className="node-chip" href="./vScriptValToClipboard">vScriptValToClipboard</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
