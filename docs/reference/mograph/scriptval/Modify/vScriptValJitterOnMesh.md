---
sidebar_position: 22
title: vScriptValJitterOnMesh
description: "Jumps each point randomly in the local tangent plane, then snaps it to the closest mesh vertex."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValJitterOnMesh

Jumps each point randomly in the local tangent plane, then snaps it to the closest mesh vertex.

<div className="node-badge-row">
  <span className="node-badge node-badge--advanced">Advanced</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValJitterOnMesh.png" alt="vScriptValJitterOnMesh node" />
</div>

vScriptValJitterOnMesh takes an array of XYZ points and a mesh. Each point is moved by a random distance up to Jitter Radius in the tangent plane at the nearest mesh vertex, then replaced by the closest mesh vertex to that position.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Jitter Radius | Float | `0.05` | Largest distance of the random move in the tangent plane, before the snap to a vertex. Minimum 0, slider 0 to 1, default 0.05. |
| Random Seed | Integer | `0` | Integer from 0, slider to 100000, default 0. |
| Animate Jitter | Float | `0` | Changes the seed with the render time when on. Default off. |
| Animation Speed | Float | `1` | Multiplies the render time for the seed steps. Minimum 0, slider 0 to 10, default 1. |
| Surface Offset | Float | `0` | Distance from the vertex along its estimated normal. Slider -1 to 1, default 0. |

<details>
<summary>+6 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Affect X | Float | `1` | X comes from the result when checked (default), otherwise it keeps the input value. |
| Affect Y | Float | `1` | Y comes from the result when checked (default), otherwise it keeps the input value. |
| Affect Z | Float | `1` | Z comes from the result when checked (default), otherwise it keeps the input value. |
| Points | DATATYPE | `—` | Point positions. |
| Mesh Points | DATATYPE | `—` | Points of the mesh that the input is compared with. |
| Mesh Faces | DATATYPE | `—` | Optional. Face index lists of the mesh, from the Edges output of vScriptValFromOBJ. Not connected: the result snaps to the closest vertex. Connected: it snaps to the closest point on the triangles. |

</details>

<details>
<summary>Read the full description</summary>

For each point the node finds the closest mesh point and builds two tangent directions from the normal there. It picks a random angle and a distance up to Jitter Radius (spread evenly over the disk), moves the point there and takes the closest mesh point to the result. Surface Offset moves it along its normal.

Without Mesh Faces the mesh points are the vertices, so the output points are vertices and a small Jitter Radius on a coarse mesh often returns the same one. With Mesh Faces connected the result is the closest point on the triangles, with the face normal.

The random values come from a hash of the point number and Random Seed (default 0), so the same Seed, points and mesh give the same result. With Animate Jitter on, the seed also changes by 12345 per whole step of render time times Animation Speed. Affect X, Y and Z keep unchecked axes.

</details>

## Example Connections

<Tabs>
<TabItem value="jitter-a-grid-on-a-loaded-mesh-and-draw" label="Jitter a grid on a loaded mesh and draw" default>

```
vScriptValPointsOnGrid.Output -> vScriptValJitterOnMesh.ArrayPoints
vScriptValFromOBJ.Points -> vScriptValJitterOnMesh.MeshPoints
vScriptValJitterOnMesh.Output -> vScriptValCameraProjection.ArrayA
vScriptValCameraProjection.Output -> vScriptValShapeRender.ArrayPoint
Background.Output -> vScriptValShapeRender.Input
```

</TabItem>
<TabItem value="jitter-scattered-points" label="Jitter scattered points">

```
vScriptValScatterOnMesh.Output -> vScriptValJitterOnMesh.ArrayPoints
vScriptValFromOBJ.Points -> vScriptValJitterOnMesh.MeshPoints
vScriptValJitterOnMesh.Output -> vScriptValTranslate.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="../Animate/vScriptValPointsJitter">vScriptValPointsJitter</a>
  <a className="node-chip" href="./vScriptValSlideOnMesh">vScriptValSlideOnMesh</a>
  <a className="node-chip" href="./vScriptValRelaxOnMesh">vScriptValRelaxOnMesh</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
