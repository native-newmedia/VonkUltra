---
sidebar_position: 1
title: vScriptValFromBinaryFile
description: "Reads a Fusion ScriptVal blob encoded object from a binary file."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValFromBinaryFile

Reads a Fusion ScriptVal blob encoded object from a binary file.

<div className="node-badge-row">
  <span className="node-badge">Core / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/scriptval/vScriptValFromBinaryFile.png" alt="vScriptValFromBinaryFile node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | Text | `—` | Path to the binary file to read and Base64-encode into the ScriptVal output. |
| Show Input | Integer | `0.0` | Shows or hides the Input connection in the Flow view. |

<details>
<summary>Read the full description</summary>

The binary file data is Base64 encoded and placed in a Lua table structure.

A sample output from this encoding process looks like: \&#123; Base64 = "SGVsbG8gV29ybGQh", Base64Size = 16, BinarySize = 12, Ext = ".txt", Filename = "Hello.txt" Source = "/Users/vfx/Desktop/Hello.txt", Type = "File", \&#125;

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValFromClipboard">vScriptValFromClipboard</a>
  <a className="node-chip" href="./vScriptValFromFile">vScriptValFromFile</a>
  <a className="node-chip" href="./vScriptValToBinaryFile">vScriptValToBinaryFile</a>
  <a className="node-chip" href="./vScriptValToClipboard">vScriptValToClipboard</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
