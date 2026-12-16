---
sidebar_position: 5
title: vArrayMatch
description: "Returns the keys of an array that match a Lua pattern."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayMatch

Returns the keys of an array that match a Lua pattern.

<div className="node-badge-row">
  <span className="node-badge">Core / Array</span>
  <span className="node-badge">Array</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/array/vArrayMatch.png" alt="vArrayMatch node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | Text | `—` | JSON array text to search. |
| Pattern | Text | `—` | Lua pattern tested against the array keys. The keys that match are returned as an array, e.g. `cryptomatte/[a-z0-9]+/manifest` to find Cryptomatte manifest entries in image metadata. |
| Show Input | Integer | `0.0` | Reveals the wire for the Input connection in the Flow view. |

<details>
<summary>Read the full description</summary>

The "Pattern" text field uses [Lua Patterns](http://lua-users.org/wiki/PatternsTutorial) to isolate values from a JSON based Array object.

Additional information about patterns can be read in the [Lua manual](https://www.lua.org/manual/5.3/manual.html#6.4.1). "`cryptomatte/[a-z0-9]+/manifest`" is a vArrayMatch Pattern that can be used to access Cryptomatte manifest image metadata. This information can be read from an EXR image via a Loader -\> vArrayFromMetadata -\> vArrayMatch node graph connection process.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayConcatenate">vArrayConcatenate</a>
  <a className="node-chip" href="./vArrayCountElement">vArrayCountElement</a>
  <a className="node-chip" href="./vArrayCountSubElements">vArrayCountSubElements</a>
  <a className="node-chip" href="./vArrayJoin">vArrayJoin</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
