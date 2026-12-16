---
sidebar_position: 1
title: vScriptValFromText
description: "Convert a Fusion Text object into a ScriptVal."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValFromText

Convert a Fusion Text object into a ScriptVal.

<div className="node-badge-row">
  <span className="node-badge">Core / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/scriptval/vScriptValFromText.png" alt="vScriptValFromText node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Text | DATATYPE | `—` | Lua table-formatted text to convert into a ScriptVal. |
| Show Input | Integer | `1.0` | Reveals the wire for the Text connection in the Flow view. |

<details>
<summary>Read the full description</summary>

This node expects a text formatted version of a Lua table structure as the input.

The result is translated into a ScriptVal object on the output.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValToText">vScriptValToText</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
