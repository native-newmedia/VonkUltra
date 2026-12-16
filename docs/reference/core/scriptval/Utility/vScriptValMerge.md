---
sidebar_position: 3
title: vScriptValMerge
description: "Dynamically join ScriptVal elements into one table."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValMerge

Dynamically join ScriptVal elements into one table.

<div className="node-badge-row">
  <span className="node-badge">Core / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/scriptval/vScriptValMerge.png" alt="vScriptValMerge node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Which | Integer | `—` | Internal control tracking how many ScriptVal inputs are currently connected. Not meant to be set manually. Every connected input is merged, regardless of this value. |
| ScriptVal1 | DATATYPE | `—` | The first ScriptVal table to merge. Connecting it reveals ScriptVal2 for the next one, and so on. |
| Show Input | Integer | `0.0` | Reveals the wire for the ScriptVal1 connection in the Flow view. |
| ScriptValN | ScriptVal | `—` | Additional input. A new input is added each time the last one is connected. |



## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValCount">vScriptValCount</a>
  <a className="node-chip" href="./vScriptValDump">vScriptValDump</a>
  <a className="node-chip" href="./vScriptValViewer">vScriptValViewer</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
