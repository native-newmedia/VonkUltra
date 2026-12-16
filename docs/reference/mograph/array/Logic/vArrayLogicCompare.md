---
sidebar_position: 6
title: vArrayLogicCompare
description: "Compares two arrays element by element and returns a 0/1 mask."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayLogicCompare

Compares two arrays element by element and returns a 0/1 mask.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / Array</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/array/vArrayLogicCompare.png" alt="vArrayLogicCompare node" />
</div>

Applies one operator to Input A and Input B at each index. The result is 1 where the comparison holds and 0 where it does not.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Compare | Dropdown | `==` | Operator: == (default), !=, &lt;, >, &lt;= or >=. |
| Input A | DATATYPE | `—` | Left side of the comparison. |
| Input B | DATATYPE | `—` | Right side of the comparison. |

<details>
<summary>Read the full description</summary>

LogicCompare checks A against B at each position with the operator chosen in Compare: ==, !=, &lt;, >, &lt;= or >=. Default is ==. The output is a mask as long as the longer input.

Missing values in the shorter array count as 0. A point entry is compared by its first value.

Feed the mask to LogicDeleteByMask, LogicAND or LogicOR to filter or combine conditions.

Use == with care on computed values, since floating point results rarely match exactly. The ScriptVal and JSON versions use the same operators. Compare is a combo, so its entries are stored by index.

</details>

## Example Connections

<Tabs>
<TabItem value="mask-points-above-a-level" label="Mask points above a level" default>

```
vArrayPointsOnGrid.Output -> vArrayLogicCompare.ArrayA
vArrayLogicCompare.Output -> vArrayLogicDeleteByMask.Mask
```

</TabItem>
<TabItem value="compare-two-lists" label="Compare two lists">

```
vArrayList.Output -> vArrayLogicCompare.ArrayA
vArrayList.Output -> vArrayLogicCompare.ArrayB
vArrayLogicCompare.Output -> vArrayLogicCount.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayLogicThreshold">vArrayLogicThreshold</a>
  <a className="node-chip" href="./vArrayLogicDeleteByMask">vArrayLogicDeleteByMask</a>
  <a className="node-chip" href="./vArrayLogicAND">vArrayLogicAND</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
