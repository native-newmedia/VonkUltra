---
sidebar_position: 4
title: vArrayLogicBetween
description: "Keeps the elements whose value is above Min and below Max."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayLogicBetween

Keeps the elements whose value is above Min and below Max.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / Array</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/array/vArrayLogicBetween.png" alt="vArrayLogicBetween node" />
</div>

Filters an array by value. An element is kept only when it is greater than Min and less than Max.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Min | Float | `0` | Lower limit. Values must be above it. Default 0. |
| Max | Float | `1` | Upper limit. Values must be below it. Default 1. |
| Show Input | Integer | `0.0` | Shows or hides the Min and Max connection points. Default off. |
| Input | DATATYPE | `—` | Array to filter. |

<details>
<summary>Read the full description</summary>

LogicBetween returns a shorter array that holds only the elements whose value lies strictly between Min and Max. Both limits are exclusive, so a value equal to Min or Max is removed. Defaults are 0 and 1. A point entry is tested by its first value and kept whole.

The node does not return a mask. It returns the kept entries in their original order. The info line shows the lowest and highest value found in the input.

Min and Max are hidden until Show Input is on, which makes them connectable.

Because entries are removed, the output can be shorter than the input and indexes shift. Use LogicCompare with LogicDeleteByMask when the mask itself is needed.

</details>

## Example Connections

<Tabs>
<TabItem value="keep-values-in-a-window" label="Keep values in a window" default>

```
vArrayPointsOnGrid.Output -> vArrayLogicBetween.ArrayA
vArrayLogicBetween.Output -> vArrayCameraProjection.Input
```

</TabItem>
<TabItem value="filter-before-projection" label="Filter before projection">

```
vArrayLine.Output -> vArrayLogicBetween.ArrayA
vArrayLogicBetween.Output -> vArrayShapeRender.ArrayPoint
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayLogicClamp">vArrayLogicClamp</a>
  <a className="node-chip" href="./vArrayLogicThreshold">vArrayLogicThreshold</a>
  <a className="node-chip" href="./vArrayLogicDeleteByMask">vArrayLogicDeleteByMask</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
