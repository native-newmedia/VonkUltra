---
sidebar_position: 3
title: vScriptValTemporalDelta
description: "Outputs how much each element changed since an earlier frame."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValTemporalDelta

Outputs how much each element changed since an earlier frame.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValTemporalDelta.png" alt="vScriptValTemporalDelta node" />
</div>

Subtracts the input at the previous frame from the input at the current frame, element by element, and returns points.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Frame Step | Integer | `1` | How many frames back to compare. Minimum 1, default 1. |
| Output Mode | Dropdown | `OUTPUT_MODE_DELTA` | Delta (default) or Position + Delta. |
| Fallback To Current | Integer | `1` | Uses the current value when the earlier frame has none. Default on. |
| Offset X | Float | `0` | Added to X of every output point. Default 0. |
| Offset Y | Float | `0` | Added to Y of every output point. Default 0. |

<details>
<summary>+2 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Offset Z | Float | `0` | Added to Z of every output point. Default 0. |
| Input | DATATYPE | `—` | Animated array to compare. |

</details>

<details>
<summary>Read the full description</summary>

TemporalDelta reads the input at the current frame and at the current frame minus Frame Step (default 1). Output Mode "Delta" returns current minus previous. "Position + Delta" returns the current points plus that change.

When the earlier frame has no value, Fallback To Current (default on) uses the current value as the previous one, giving a delta of 0. With it off the previous values count as missing and the delta equals the current value.

Offset X, Y and Z (default 0) are added to every output point. The result is always returned as X, Y, Z points. The ScriptVal and JSON versions give the same values; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="motion-vectors" label="Motion vectors" default>

```
vScriptValPointsOnGrid.Output -> vScriptValTemporalDelta.Input
vScriptValTemporalDelta.Output -> vScriptValShapeRender.ArrayPoint
```

</TabItem>
<TabItem value="overshoot-by-the-motion" label="Overshoot by the motion">

```
vScriptValDisplaceValues.Output -> vScriptValTemporalDelta.Input
vScriptValTemporalDelta.Output -> vScriptValTranslate.ArrayA
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValTemporalSmooth">vScriptValTemporalSmooth</a>
  <a className="node-chip" href="./vScriptValTemporalTimeShift">vScriptValTemporalTimeShift</a>
  <a className="node-chip" href="./vScriptValTemporalSolverStep">vScriptValTemporalSolverStep</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
