---
sidebar_position: 6
title: vArrayFromMetadata
description: "Casts metadata to an array."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayFromMetadata

Casts metadata to an array.

<div className="node-badge-row">
  <span className="node-badge">Core / Array</span>
  <span className="node-badge">Array</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/array/vArrayFromMetadata.png" alt="vArrayFromMetadata node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | Image | `—` | Image whose metadata is converted into a JSON array. Useful for parsing things like an EXR's Cryptomatte matte manifest. |

<details>
<summary>Read the full description</summary>

This node translates metadata records into a JSON based array structure.

This supports tasks like parsing EXR formatted image metadata to extract Cryptomatte matte manifest records.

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
