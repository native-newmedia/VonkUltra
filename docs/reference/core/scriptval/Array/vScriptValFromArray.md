---
sidebar_position: 1
title: vScriptValFromArray
description: "Casts a JSON array into a ScriptVal object."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValFromArray

Casts a JSON array into a ScriptVal object.

<div className="node-badge-row">
  <span className="node-badge">Core / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/scriptval/vScriptValFromArray.png" alt="vScriptValFromArray node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Text | DATATYPE | `—` | JSON array text to cast into a ScriptVal Lua table. |
| Sort List | Integer | `0.0` | Sorts the entries with table.sort before output. Affects array-style lists only. Object keys keep their order. |

<details>
<summary>Read the full description</summary>

This node takes a Text datatype based JSON array as the input which is translated into a ScriptVal based output.

The "Sort List" checkbox sorts array-style lists in the result with table.sort.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValToArray">vScriptValToArray</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
