---
sidebar_position: 2
title: vArrayAccumulatorXform
description: "Joins an array over a frame range, moving and rotating each sample more than the last."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayAccumulatorXform

Joins an array over a frame range, moving and rotating each sample more than the last.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / Array</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/array/vArrayAccumulatorXform.png" alt="vArrayAccumulatorXform node" />
</div>

Samples Input at each frame from Start Frame to End Frame and concatenates the samples. Sample n is offset and rotated by n times the Offset and Rotate values.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | DATATYPE | `—` | Array to sample at each frame. |
| Start Frame | Integer | `0` | First frame sampled. Minimum 0, default 0. |
| End Frame | Integer | `0` | Last frame sampled. Minimum 0, default 0. |
| Step | Float | `1` | Frame step between samples. Minimum 1, default 1. |
| Offset X | Float | `0` | Offset added per sample in X. Default 0. |

<details>
<summary>+6 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Offset Y | Float | `0` | Offset added per sample in Y. Default 0. |
| Offset Z | Float | `0` | Offset added per sample in Z. Default 0. |
| Rotate X | Float | `0` | Rotation in degrees added per sample about X. Default 0. |
| Rotate Y | Float | `0` | Rotation in degrees added per sample about Y. Default 0. |
| Rotate Z | Float | `0` | Rotation in degrees added per sample about Z. Default 0. |
| Show Input | Integer | `0.0` | Shows or hides the range and transform controls. Default off. |

</details>

<details>
<summary>Read the full description</summary>

AccumulatorXform reads the input at each frame of the range, from Start Frame to End Frame in steps of Step, and appends the points of every sample to one output. Defaults are 0, 0 and 1.

Each sample is rotated and then offset. The first sample has no transform; sample n uses n times Offset X, Y, Z and n times Rotate X, Y, Z. Rotation is in degrees and applied about X, then Y, then Z. Entries that are not points are appended unchanged.

Use it to stack a moving source into a spiral or a trail. Show Input hides or shows the range and transform controls. The ScriptVal and JSON versions give the same values; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="spiral-from-a-moving-circle" label="Spiral from a moving circle" default>

```
vArrayPointsOnCircle.Output -> vArrayAccumulatorXform.Input
vArrayAccumulatorXform.Output -> vArrayCameraProjection.ArrayA
vArrayCameraProjection.Output -> vArrayShapeRender.ArrayPoint
```

</TabItem>
<TabItem value="stacked-copies" label="Stacked copies">

```
vArrayPointsOnGrid.Output -> vArrayAccumulatorXform.Input
vArrayAccumulatorXform.Output -> vArrayLogicCount.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayAccumulatorOBJ">vArrayAccumulatorOBJ</a>
  <a className="node-chip" href="./vArrayTemporalTrails">vArrayTemporalTrails</a>
  <a className="node-chip" href="../Modify/vArrayTranslate">vArrayTranslate</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
