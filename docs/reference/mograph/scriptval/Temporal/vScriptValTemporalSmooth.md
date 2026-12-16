---
sidebar_position: 4
title: vScriptValTemporalSmooth
description: "Smooths an animated array over time by blending toward the previous frame."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValTemporalSmooth

Smooths an animated array over time by blending toward the previous frame.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValTemporalSmooth.png" alt="vScriptValTemporalSmooth node" />
</div>

Output is the previous frame moved toward the current one by Smooth Factor.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Smooth Factor | Float | `0.2` | Share of the change that is applied. Range 0 to 1, default 0.2. |
| Frame Step | Integer | `1` | How many frames back the previous value is read. Minimum 1, default 1. |
| Fallback To Current | Integer | `1` | Uses the current value when the earlier frame has none. Default on. |
| Input | DATATYPE | `—` | Animated array to smooth. |

<details>
<summary>Read the full description</summary>

TemporalSmooth reads the input at the current frame and at the current frame minus Frame Step. The result is previous + (current - previous) x Smooth Factor, applied to every number in the array.

Smooth Factor runs from 0 to 1, default 0.2. At 1 the output equals the current frame; at 0 it equals the previous frame. The previous frame is the raw input, not an earlier smoothed result, so the filter has a one-frame memory.

When the earlier frame has no value, Fallback To Current (default on) uses the current value, so the first frame passes unchanged. The ScriptVal and JSON versions give the same values; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="smooth-animated-points" label="Smooth animated points" default>

```
vScriptValDisplaceValues.Output -> vScriptValTemporalSmooth.Input
vScriptValTemporalSmooth.Output -> vScriptValShapeRender.ArrayPoint
```

</TabItem>
<TabItem value="smooth-then-project" label="Smooth then project">

```
vScriptValTemporalSmooth.Output -> vScriptValCameraProjection.ArrayA
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValTemporalSolverStep">vScriptValTemporalSolverStep</a>
  <a className="node-chip" href="./vScriptValTemporalDelta">vScriptValTemporalDelta</a>
  <a className="node-chip" href="./vScriptValTemporalTimeShift">vScriptValTemporalTimeShift</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
