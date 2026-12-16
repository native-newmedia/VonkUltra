---
sidebar_position: 5
title: vScriptValTemporalSolverStep
description: "Mixes the current frame with the previous frame using add, multiply or lerp."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValTemporalSolverStep

Mixes the current frame with the previous frame using add, multiply or lerp.

<div className="node-badge-row">
  <span className="node-badge node-badge--advanced">Advanced</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValTemporalSolverStep.png" alt="vScriptValTemporalSolverStep node" />
</div>

Combines the input at the current frame with the input at the previous frame, then blends the result back with the current frame by Feedback Blend.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Operation | Dropdown | `Add` | Add (default), Multiply or Lerp. |
| Feedback Blend | Float | `0.5` | Mix between the current frame (0) and the combined result (1). Range 0 to 1, default 0.5. |
| Lerp Amount | Float | `0.5` | Used by Lerp. 0 gives the previous frame, 1 the current. Default 0.5. |
| Clamp Displacement | Integer | `0` | Limits the combined result to Max Displacement from the current value. Default off. |
| Max Displacement | Float | `0.1` | Largest move allowed when Clamp Displacement is on. Default 0.1. |

<details>
<summary>+3 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Frame Step | Integer | `1` | How many frames back the previous value is read. Minimum 1, default 1. |
| Reset | Integer | `0` | Ignores the previous frame when on. Default off. |
| Input | DATATYPE | `—` | Animated array. |

</details>

<details>
<summary>Read the full description</summary>

TemporalSolverStep combines the current and previous frame with Operation: Add (default), Multiply or Lerp. Lerp moves from previous toward current by Lerp Amount (default 0.5). The combined result is then blended with the current frame by Feedback Blend, default 0.5.

Clamp Displacement limits how far the combined result may move from the current value to Max Displacement per number, default 0.1, when it is on. The default is off.

Reset (default off) ignores the previous frame, so the output equals the input. With no previous frame the input passes through unchanged. The previous frame is read from the input at the earlier frame, not from this node's last output. The ScriptVal and JSON versions give the same values; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="echo-of-the-previous-frame" label="Echo of the previous frame" default>

```
vScriptValDisplaceValues.Output -> vScriptValTemporalSolverStep.Input
vScriptValTemporalSolverStep.Output -> vScriptValShapeRender.ArrayPoint
```

</TabItem>
<TabItem value="limited-drift" label="Limited drift">

```
vScriptValPointsOnGrid.Output -> vScriptValTemporalSolverStep.Input
vScriptValTemporalSolverStep.Output -> vScriptValCameraProjection.ArrayA
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValTemporalSmooth">vScriptValTemporalSmooth</a>
  <a className="node-chip" href="./vScriptValTemporalDelta">vScriptValTemporalDelta</a>
  <a className="node-chip" href="./vScriptValTemporalTrails">vScriptValTemporalTrails</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
