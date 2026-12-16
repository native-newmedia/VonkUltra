---
sidebar_position: 16
title: vArrayLogicXOR
description: "Combines two masks, giving 1 where exactly one is above 0."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayLogicXOR

Combines two masks, giving 1 where exactly one is above 0.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / Array</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/array/vArrayLogicXOR.png" alt="vArrayLogicXOR node" />
</div>

Outputs 1 where one of Mask A and Mask B is above 0 and the other is not, otherwise 0.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Mask A | DATATYPE | `—` | First mask. A value above 0 counts as set. |
| Mask B | DATATYPE | `—` | Second mask. A value above 0 counts as set. |

<details>
<summary>Read the full description</summary>

LogicXOR compares Mask A and Mask B element by element. The result is 1 where exactly one of the two values is above 0. When both or neither are set the result is 0.

The output is as long as the longer input, and missing values count as 0. A point entry is read by its first value. The result holds only 0 and 1 values.

It has no controls. Use it to find where two masks disagree, or to toggle a selection with a second mask. The ScriptVal and JSON versions give the same values; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="where-two-tests-disagree" label="Where two tests disagree" default>

```
vArrayLogicThreshold.Output -> vArrayLogicXOR.MaskA
vArrayLogicBetween.Output -> vArrayLogicXOR.MaskB
vArrayLogicXOR.Output -> vArrayLogicDeleteByMask.Mask
```

</TabItem>
<TabItem value="count-differences" label="Count differences">

```
vArrayLogicCompare.Output -> vArrayLogicXOR.MaskA
vArrayLogicXOR.Output -> vArrayLogicCount.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayLogicOR">vArrayLogicOR</a>
  <a className="node-chip" href="./vArrayLogicAND">vArrayLogicAND</a>
  <a className="node-chip" href="./vArrayLogicNOT">vArrayLogicNOT</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
