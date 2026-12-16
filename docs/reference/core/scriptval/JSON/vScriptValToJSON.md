---
sidebar_position: 2
title: vScriptValToJSON
description: "Casts a ScriptVal object into JSON text."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValToJSON

Casts a ScriptVal object into JSON text.

<div className="node-badge-row">
  <span className="node-badge">Core / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/scriptval/vScriptValToJSON.png" alt="vScriptValToJSON node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| ScriptVal | ScriptVal | `—` | ScriptVal Lua table to cast into JSON text. |
| Sort List | Integer | `0.0` | Sorts the entries with table.sort before output. Affects array-style lists only. Object keys keep their order. |

<details>
<summary>Read the full description</summary>

This node takes a ScriptVal datatype as the input which is translated into a JSON Text datatype based output.

The "Sort List" checkbox sorts array-style lists in the result with table.sort.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValFromJSON">vScriptValFromJSON</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
