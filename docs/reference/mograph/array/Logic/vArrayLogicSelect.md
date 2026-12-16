---
sidebar_position: 14
title: vArrayLogicSelect
description: "Takes each point from A where the mask is above 0, otherwise from B."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayLogicSelect

Takes each point from A where the mask is above 0, otherwise from B.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / Array</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/array/vArrayLogicSelect.png" alt="vArrayLogicSelect node" />
</div>

Chooses between Input A and Input B at every index using Mask. The output is a list of points.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Mask | DATATYPE | `—` | Mask array. A value above 0 selects Input A. |
| Input A | DATATYPE | `—` | Points used where the mask is above 0. |
| Input B | DATATYPE | `—` | Points used elsewhere. |

<details>
<summary>Read the full description</summary>

LogicSelect builds a point list. At each index it takes the point from Input A when the Mask value is above 0 and from Input B otherwise. The output is as long as the longest of the three inputs.

Every entry is returned as a three-value point. A plain number becomes (n, 0, 0) and a missing entry becomes (0, 0, 0), so plain number inputs come out as points.

There are no controls. Use it to switch between two layouts per element, for example a grid and a circle driven by a mask. The ScriptVal and JSON versions give the same values; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="blend-grid-and-line-by-mask" label="Blend grid and line by mask" default>

```
vArrayLogicGroupByExpr.Output -> vArrayLogicSelect.Mask
vArrayPointsOnGrid.Output -> vArrayLogicSelect.ArrayA
vArrayLine.Output -> vArrayLogicSelect.ArrayB
vArrayLogicSelect.Output -> vArrayShapeRender.ArrayPoint
```

</TabItem>
<TabItem value="threshold-choice" label="Threshold choice">

```
vArrayLogicThreshold.Output -> vArrayLogicSelect.Mask
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayLogicPartition">vArrayLogicPartition</a>
  <a className="node-chip" href="./vArrayLogicFallback">vArrayLogicFallback</a>
  <a className="node-chip" href="./vArrayLogicThreshold">vArrayLogicThreshold</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
