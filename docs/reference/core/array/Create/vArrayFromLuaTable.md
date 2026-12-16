---
sidebar_position: 4
title: vArrayFromLuaTable
description: "Casts a Lua Table to an array."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayFromLuaTable

Casts a Lua Table to an array.

<div className="node-badge-row">
  <span className="node-badge">Core / Array</span>
  <span className="node-badge">Array</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/array/vArrayFromLuaTable.png" alt="vArrayFromLuaTable node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | Text | `—` | Lua table-formatted text to cast into an array. The same format used by Fusion `.comp`/`.setting` files, Reactor `.atom` packages, `.prefs` files, and Lua metadata tables. |
| Show Input | Integer | `1.0` | Reveals the wire for the Input connection in the Flow view. |

<details>
<summary>Read the full description</summary>

A Lua table structure is used as the underlying format for Fusion .comp files, Fusion macro/effects template .setting files, Reactor .atom packages, Fusion preference .prefs, and for Lua metadata table results.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayFromCSV">vArrayFromCSV</a>
  <a className="node-chip" href="./vArrayFromDataWindow">vArrayFromDataWindow</a>
  <a className="node-chip" href="./vArrayFromJSON">vArrayFromJSON</a>
  <a className="node-chip" href="./vArrayFromMediaIn">vArrayFromMediaIn</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
