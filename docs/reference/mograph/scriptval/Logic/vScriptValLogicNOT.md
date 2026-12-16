---
sidebar_position: 11
title: vScriptValLogicNOT
description: "Inverts a mask: values above 0 become 0, everything else becomes 1."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValLogicNOT

Inverts a mask: values above 0 become 0, everything else becomes 1.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValLogicNOT.png" alt="vScriptValLogicNOT node" />
</div>

Outputs 0 where the input is above 0 and 1 where it is 0 or below.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | DATATYPE | `—` | Mask to invert. |

<details>
<summary>Read the full description</summary>

LogicNOT flips a mask element by element. A value above 0 gives 0; zero and negative values give 1. A point entry is tested by its first value.

The output has the same length as the input and holds only 0 and 1 values. An empty input gives an empty output.

It has no controls. Place it after LogicCompare, LogicThreshold or LogicGroupByExpr to reverse their result, or in front of LogicAND and LogicOR to build NAND and NOR logic. The ScriptVal and JSON versions give the same values; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="delete-the-unmasked-points" label="Delete the unmasked points" default>

```
vScriptValLogicThreshold.Output -> vScriptValLogicNOT.Input
vScriptValLogicNOT.Output -> vScriptValLogicDeleteByMask.Mask
```

</TabItem>
<TabItem value="nand" label="NAND">

```
vScriptValLogicAND.Output -> vScriptValLogicNOT.Input
vScriptValLogicNOT.Output -> vScriptValLogicCount.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValLogicAND">vScriptValLogicAND</a>
  <a className="node-chip" href="./vScriptValLogicOR">vScriptValLogicOR</a>
  <a className="node-chip" href="./vScriptValLogicXOR">vScriptValLogicXOR</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
