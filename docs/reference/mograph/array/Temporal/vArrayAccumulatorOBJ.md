---
sidebar_position: 1
title: vArrayAccumulatorOBJ
description: "Joins the points and edges of an OBJ over a frame range into one mesh."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayAccumulatorOBJ

Joins the points and edges of an OBJ over a frame range into one mesh.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / Array</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/array/vArrayAccumulatorOBJ.png" alt="vArrayAccumulatorOBJ node" />
</div>

Samples Points 1 and Edges 1 at each frame from Start Frame to End Frame and concatenates them. Edge indices are shifted so they still point at the right vertices.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Points 1 | DATATYPE | `—` | Points to sample at each frame. |
| Edges 1 | DATATYPE | `—` | Edge index lists to sample at each frame. |
| Start Frame | Integer | `0` | First frame sampled. Minimum 0, default 0. |
| End Frame | Integer | `0` | Last frame sampled. Minimum 0, default 0. |
| Step | Float | `1` | Frame step between samples. Minimum 1, default 1. |

<details>
<summary>+1 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Show Input | Integer | `0.0` | Shows or hides the range controls. Default off. |

</details>

<details>
<summary>Read the full description</summary>

AccumulatorOBJ evaluates its inputs at every frame from Start Frame to End Frame in steps of Step, and appends the points and the edge lists of each frame to one output. Defaults are 0, 0 and 1, so it outputs a single frame until the range is widened.

Edge indices of each frame are increased by the number of points already added, so the edges of the later frames connect their own copies of the vertices.

The inputs are read at the sample frames, not at the current frame, so an animated OBJ source gives a trail of meshes. Show Input hides or shows the range controls. The ScriptVal and JSON versions give the same values; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="mesh-trail-of-an-animated-obj" label="Mesh trail of an animated OBJ" default>

```
vArrayFromOBJ.Points -> vArrayAccumulatorOBJ.Points1
vArrayFromOBJ.Edges -> vArrayAccumulatorOBJ.Edges1
vArrayAccumulatorOBJ.OutputPoints -> vArrayCameraProjection.ArrayA
```

</TabItem>
<TabItem value="feed-a-mesh-tool" label="Feed a mesh tool">

```
vArrayAccumulatorOBJ.OutputPoints -> vArrayMergeOBJ.Points1
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayAccumulatorXform">vArrayAccumulatorXform</a>
  <a className="node-chip" href="./vArrayTemporalTrails">vArrayTemporalTrails</a>
  <a className="node-chip" href="../Create/vArrayFromOBJ">vArrayFromOBJ</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
