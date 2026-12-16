---
sidebar_position: 1
title: vArrayLogicAND
description: "Combines two 0/1 masks, giving 1 only where both are above 0."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayLogicAND

Combines two 0/1 masks, giving 1 only where both are above 0.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / Array</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/array/vArrayLogicAND.png" alt="vArrayLogicAND node" />
</div>

Takes Mask A and Mask B and returns a mask as long as the longer input. A value counts as set when it is above 0.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Mask A | DATATYPE | `—` | First 0/1 mask. A value above 0 counts as set. |
| Mask B | DATATYPE | `—` | Second 0/1 mask. A value above 0 counts as set. |

<details>
<summary>Read the full description</summary>

LogicAND compares Mask A and Mask B element by element. The output is 1 where both values are above 0 and 0 everywhere else, so negative values count as not set. A point entry is read by its first value.

The output is as long as the longer input. Missing values in the shorter mask count as 0, so an AND with a shorter mask clears the tail.

There are no controls. Use the result as the Mask input of LogicDeleteByMask or the other mask tools.

The output is written as a standard array object, so it can go straight into any node that reads a mask. The ScriptVal and JSON versions give the same values.

</details>

## Example Connections

<Tabs>
<TabItem value="two-comparisons-combined" label="Two comparisons combined" default>

```
vArrayLogicCompare.Output -> vArrayLogicAND.MaskA
vArrayLogicBetween.Output -> vArrayLogicAND.MaskB
vArrayLogicAND.Output -> vArrayLogicDeleteByMask.Mask
```

</TabItem>
<TabItem value="two-bands-of-a-mask" label="Two bands of a mask">

```
vArrayLogicCompare.Output -> vArrayLogicAND.MaskA
vArrayLogicCompare.Output -> vArrayLogicAND.MaskB
vArrayLogicAND.Output -> vArrayLogicCount.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayLogicOR">vArrayLogicOR</a>
  <a className="node-chip" href="./vArrayLogicNOT">vArrayLogicNOT</a>
  <a className="node-chip" href="./vArrayLogicDeleteByMask">vArrayLogicDeleteByMask</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
