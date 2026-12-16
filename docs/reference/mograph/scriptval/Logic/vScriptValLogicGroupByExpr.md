---
sidebar_position: 10
title: vScriptValLogicGroupByExpr
description: "Builds a 0/1 mask by evaluating an expression for each element."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValLogicGroupByExpr

Builds a 0/1 mask by evaluating an expression for each element.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValLogicGroupByExpr.png" alt="vScriptValLogicGroupByExpr node" />
</div>

Evaluates a preset or a custom expression at every index. The expression can use index, value, x, y and z. The result is 1 where it is true.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Preset | Dropdown | `Custom` | Custom (default), Value > 0, Even Index, Distance &lt; 0.5, X > 0, Y > 0 or Z > 0. |
| Distance Threshold | Float | `0.5` | Limit for the Distance preset. Slider 0 to 2, default 0.5. |
| Expression | Text | `—` | Used with the Custom preset. Default "value > 0". |
| Input | DATATYPE | `—` | Array of numbers or points to test. |

<details>
<summary>Read the full description</summary>

LogicGroupByExpr outputs a mask with one entry per input element. Preset chooses the test: Custom (default, uses Expression), Value > 0, Even Index, Distance &lt; 0.5, X > 0, Y > 0 or Z > 0. The Distance preset compares the length of the point with Distance Threshold, default 0.5.

Expression uses index (starting at 0), value, x, y and z, plus abs, acos, asin, atan, ceil, cos, exp, floor, log, max, min, pi, pow, sin, sqrt and tan. The default is "value > 0". A number result counts as true when above 0.

An expression that fails to compile or contains a blocked word gives an empty mask. A runtime error gives 0 for that element.

</details>

## Example Connections

<Tabs>
<TabItem value="delete-points-far-from-the-origin" label="Delete points far from the origin" default>

```
vScriptValPointsOnGrid.Output -> vScriptValLogicGroupByExpr.Input
vScriptValLogicGroupByExpr.Output -> vScriptValLogicDeleteByMask.Mask
vScriptValPointsOnGrid.Output -> vScriptValLogicDeleteByMask.Input
```

</TabItem>
<TabItem value="every-other-point" label="Every other point">

```
vScriptValLogicGroupByExpr.Output -> vScriptValLogicPartition.Mask
vScriptValLine.Output -> vScriptValLogicPartition.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValLogicCompare">vScriptValLogicCompare</a>
  <a className="node-chip" href="./vScriptValLogicDeleteByMask">vScriptValLogicDeleteByMask</a>
  <a className="node-chip" href="./vScriptValLogicPartition">vScriptValLogicPartition</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
