---
sidebar_position: 7
title: vArrayTemporalTrails
description: "Collects the points of the last frames into one array."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayTemporalTrails

Collects the points of the last frames into one array.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / Array</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/array/vArrayTemporalTrails.png" alt="vArrayTemporalTrails node" />
</div>

Reads the input at the current frame and the History Length minus 1 frames before it, and joins the points in one array.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| History Length | Integer | `12` | Number of frames collected. Minimum 1, default 12. |
| Frame Step | Integer | `1` | Spacing between sampled frames. Minimum 1, default 1. |
| Oldest First | Integer | `1` | Orders the samples from the oldest frame to the current one. Default on. |
| Input | DATATYPE | `—` | Animated array. |

<details>
<summary>Read the full description</summary>

TemporalTrails samples the input at the current frame and at earlier frames spaced by Frame Step. History Length (default 12) sets how many frames are sampled, so the output holds up to that many copies of the input.

Oldest First (default on) orders the samples from the oldest frame to the current one. With it off the current frame comes first. Frames that return no value are skipped.

The points are appended without a transform. Use AccumulatorXform instead when each sample should be offset or rotated. The ScriptVal and JSON versions give the same values; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="trail-behind-a-moving-point-set" label="Trail behind a moving point set" default>

```
vArrayPointsOnCircle.Output -> vArrayTemporalTrails.Input
vArrayTemporalTrails.Output -> vArrayCameraProjection.ArrayA
vArrayCameraProjection.Output -> vArrayShapeRender.ArrayPoint
```

</TabItem>
<TabItem value="sparse-trail" label="Sparse trail">

```
vArrayTemporalTrails.Output -> vArrayLogicCount.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayAccumulatorXform">vArrayAccumulatorXform</a>
  <a className="node-chip" href="./vArrayTemporalTimeShift">vArrayTemporalTimeShift</a>
  <a className="node-chip" href="./vArrayTemporalSmooth">vArrayTemporalSmooth</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
