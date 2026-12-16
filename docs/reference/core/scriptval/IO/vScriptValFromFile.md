---
sidebar_position: 3
title: vScriptValFromFile
description: "Reads a Fusion ScriptVal object from a file."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValFromFile

Reads a Fusion ScriptVal object from a file.

<div className="node-badge-row">
  <span className="node-badge">Core / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/scriptval/vScriptValFromFile.png" alt="vScriptValFromFile node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | Text | `—` | Path to a Lua table-formatted text file to read. |
| Show Input | Integer | `0.0` | Shows or hides the Input connection in the Flow view. |

<details>
<summary>Read the full description</summary>

This node reads a text formatted version of a Lua table structure from disk.

The result is translated into a ScriptVal object on the output.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValFromBinaryFile">vScriptValFromBinaryFile</a>
  <a className="node-chip" href="./vScriptValFromClipboard">vScriptValFromClipboard</a>
  <a className="node-chip" href="./vScriptValToBinaryFile">vScriptValToBinaryFile</a>
  <a className="node-chip" href="./vScriptValToClipboard">vScriptValToClipboard</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
