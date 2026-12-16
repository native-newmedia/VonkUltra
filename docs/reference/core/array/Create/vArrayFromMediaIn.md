---
sidebar_position: 5
title: vArrayFromMediaIn
description: "Casts a Resolve MediaIn MediaProps to an array."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayFromMediaIn

Casts a Resolve MediaIn MediaProps to an array.

<div className="node-badge-row">
  <span className="node-badge">Core / Array</span>
  <span className="node-badge">Array</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/array/vArrayFromMediaIn.png" alt="vArrayFromMediaIn node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| MediaIn Input | Image | `—` | The image connected directly from a MediaIn node. Its MediaProps record is converted into this node's output array. |
| Show Input | Integer | `1.0` | Reveals the wire for the MediaIn Input connection in the Flow view. |

<details>
<summary>Read the full description</summary>

This makes it possible to read MediaPool/Edit page timeline information provided by a MediaIn node.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayFromCSV">vArrayFromCSV</a>
  <a className="node-chip" href="./vArrayFromDataWindow">vArrayFromDataWindow</a>
  <a className="node-chip" href="./vArrayFromJSON">vArrayFromJSON</a>
  <a className="node-chip" href="./vArrayFromLuaTable">vArrayFromLuaTable</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
