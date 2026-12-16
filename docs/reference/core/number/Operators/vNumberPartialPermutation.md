---
sidebar_position: 16
title: vNumberPartialPermutation
description: "Returns index combinations as JSON array text."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vNumberPartialPermutation

Returns index combinations as JSON array text.

<div className="node-badge-row">
  <span className="node-badge">Core / Number</span>
  <span className="node-badge">Number</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/number/vNumberPartialPermutation.png" alt="vNumberPartialPermutation node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Possibilities | Float | `0` | Number of items to choose from. Passed to the combs helper as its second argument. |
| Selection | Float | `0` | Number of items in each combination. Passed to the combs helper as its first argument. The output is JSON text listing index combinations, not the count of permutations. |
| Show Input | Integer | `0.0` | Reveals the wires for the Possibilities/Selection connections in the Flow view. |



## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vNumberAbsolute">vNumberAbsolute</a>
  <a className="node-chip" href="./vNumberAdd">vNumberAdd</a>
  <a className="node-chip" href="./vNumberCeil">vNumberCeil</a>
  <a className="node-chip" href="./vNumberClamp">vNumberClamp</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
