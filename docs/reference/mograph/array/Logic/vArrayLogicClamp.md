---
sidebar_position: 5
title: vArrayLogicClamp
description: "Limits every value, and every X, Y and Z, to a Min and Max range."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayLogicClamp

Limits every value, and every X, Y and Z, to a Min and Max range.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / Array</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/array/vArrayLogicClamp.png" alt="vArrayLogicClamp node" />
</div>

Clamps the input to Min and Max. Output clamps the first value of each entry; Output XYZ clamps all three components of each entry.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Min | Float | `0.0` | Lower limit. Default 0. |
| Max | Float | `1.0` | Upper limit. Default 1. |
| Input | DATATYPE | `—` | Array of numbers or points. |

<details>
<summary>Read the full description</summary>

LogicClamp restricts values to the range from Min to Max. Defaults are 0 and 1. Output returns a flat list with one clamped value per entry, using the first value of each entry.

Output XYZ returns a list of points where X, Y and Z of every entry are clamped separately. A plain number becomes a point with Y and Z of 0.

Min and Max are not swapped when Min is larger, so set them in order.

Only values outside the range change; values inside pass through. The same Min and Max apply to every component, so use separate clamps when X, Y and Z need different limits.

</details>

## Example Connections

<Tabs>
<TabItem value="clamp-generated-points" label="Clamp generated points" default>

```
vArrayPointsOnGrid.Output -> vArrayLogicClamp.Input
vArrayLogicClamp.OutputXYZ -> vArrayCameraProjection.Input
```

</TabItem>
<TabItem value="clamp-then-offset" label="Clamp then offset">

```
vArrayPointsOnGrid.Output -> vArrayLogicClamp.Input
vArrayLogicClamp.Output -> vArrayTranslate.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayLogicBetween">vArrayLogicBetween</a>
  <a className="node-chip" href="./vArrayLogicThreshold">vArrayLogicThreshold</a>
  <a className="node-chip" href="../Modify/vArrayMapRange">vArrayMapRange</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
