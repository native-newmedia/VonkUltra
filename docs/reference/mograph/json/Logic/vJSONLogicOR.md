---
sidebar_position: 12
title: vJSONLogicOR
description: "Combines two masks, giving 1 where either is above 0."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vJSONLogicOR

Combines two masks, giving 1 where either is above 0.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / JSON</span>
  <span className="node-badge">JSON</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/json/vJSONLogicOR.png" alt="vJSONLogicOR node" />
</div>

Outputs 1 where Mask A or Mask B is above 0, otherwise 0. A second output returns Mask A unchanged.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Mask A | DATATYPE | `—` | First mask. A value above 0 counts as set. |
| Mask B | DATATYPE | `—` | Second mask. A value above 0 counts as set. |

<details>
<summary>Read the full description</summary>

LogicOR compares Mask A and Mask B element by element. The result is 1 where at least one value is above 0 and 0 otherwise. The output is as long as the longer input, and missing values count as 0.

Passthrough returns Mask A unchanged, so the node can be placed in a chain without breaking the branch.

There are no controls. Combine it with LogicNOT, LogicAND and LogicXOR to build other conditions from simple comparisons. The ScriptVal and JSON versions give the same values; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="two-conditions" label="Two conditions" default>

```
vJSONLogicThreshold.Output -> vJSONLogicOR.MaskA
vJSONLogicBetween.Output -> vJSONLogicOR.MaskB
vJSONLogicOR.Output -> vJSONLogicDeleteByMask.Mask
```

</TabItem>
<TabItem value="count-either" label="Count either">

```
vJSONLogicCompare.Output -> vJSONLogicOR.MaskA
vJSONLogicOR.Output -> vJSONLogicCount.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vJSONLogicAND">vJSONLogicAND</a>
  <a className="node-chip" href="./vJSONLogicXOR">vJSONLogicXOR</a>
  <a className="node-chip" href="./vJSONLogicNOT">vJSONLogicNOT</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
