---
sidebar_position: 2
title: vJSONAppendGroup
description: "Append several arrays into one array."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vJSONAppendGroup

Append several arrays into one array.

<div className="node-badge-row">
  <span className="node-badge">Mograph / JSON</span>
  <span className="node-badge">JSON</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/json/vJSONAppendGroup.png" alt="vJSONAppendGroup node" />
</div>

Joins the arrays of all connected inputs in order into one output array. A new input appears each time the last one is connected, up to 64.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Which | Integer | `—` | — |
| Input 1 | DATATYPE | `—` | — |
| Show Input | Integer | `1.0` | Shows the array input socket on the node. |
| Input N | DATATYPE | `—` | Array input N. A new input appears when the last one is connected. Up to 64 inputs. |




{/*
Rendered from content-pipeline record (imported). Some parameter text is pending.
*/}
