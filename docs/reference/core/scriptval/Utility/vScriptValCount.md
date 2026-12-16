---
sidebar_position: 1
title: vScriptValCount
description: "Count the number of items in a Fusion ScriptVal object."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValCount

Count the number of items in a Fusion ScriptVal object.

<div className="node-badge-row">
  <span className="node-badge">Core / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/scriptval/vScriptValCount.png" alt="vScriptValCount node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| ScriptVal | ScriptVal | `—` | ScriptVal array to count. Output is the number of elements at this level of the hierarchy. Useful for driving a vTextAccumulator's EndFrame to step through each element. |

<details>
<summary>Read the full description</summary>

This node returns a number data type that indicates how many array elements exist at this level in a ScriptVal hierarchy.

This return value could be used to drive a vTextAccumulator node's EndFrame attribute if you wanted to increment through each of the array elements.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValDump">vScriptValDump</a>
  <a className="node-chip" href="./vScriptValMerge">vScriptValMerge</a>
  <a className="node-chip" href="./vScriptValViewer">vScriptValViewer</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
