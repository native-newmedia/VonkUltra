---
sidebar_position: 1
title: vScriptValFromJSON
description: "Casts JSON text into a ScriptVal object."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValFromJSON

Casts JSON text into a ScriptVal object.

<div className="node-badge-row">
  <span className="node-badge">Core / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/scriptval/vScriptValFromJSON.png" alt="vScriptValFromJSON node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Text | DATATYPE | `—` | JSON text to cast into a ScriptVal Lua table. |
| Sort List | Integer | `0.0` | Sorts the entries with table.sort before output. Affects array-style lists only. Object keys keep their order. |

<details>
<summary>Read the full description</summary>

This node takes a Text datatype based JSON as the input which is translated into a ScriptVal datatype based output.

The "Sort List" checkbox sorts array-style lists in the result with table.sort.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValToJSON">vScriptValToJSON</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
