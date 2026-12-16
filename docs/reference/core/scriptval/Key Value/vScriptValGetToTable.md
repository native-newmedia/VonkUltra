---
sidebar_position: 6
title: vScriptValGetToTable
description: "Gets the value of a ScriptVal key as a table."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValGetToTable

Gets the value of a ScriptVal key as a table.

<div className="node-badge-row">
  <span className="node-badge">Core / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/scriptval/vScriptValGetToTable.png" alt="vScriptValGetToTable node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| ScriptVal | DATATYPE | `—` | ScriptVal object to query. |
| Key | Text | `—` | The key to look up, returned as a ScriptVal (table). |
| Show Input | Integer | `0.0` | Reveals the wire for the ScriptVal connection in the Flow view. |
| Get Key | Float | `—` | Renames this node to `scriptval_&lt;Key>`, making it easy to identify which key it reads at a glance. |

<details>
<summary>Read the full description</summary>

The output from the vScriptValGetToTable node is a ScriptVal based data type.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValGetElementToNumber">vScriptValGetElementToNumber</a>
  <a className="node-chip" href="./vScriptValGetElementToTable">vScriptValGetElementToTable</a>
  <a className="node-chip" href="./vScriptValGetElementToText">vScriptValGetElementToText</a>
  <a className="node-chip" href="./vScriptValGetElementXYZToNumber">vScriptValGetElementXYZToNumber</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
