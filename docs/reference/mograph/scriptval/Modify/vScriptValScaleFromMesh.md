---
sidebar_position: 54
title: vScriptValScaleFromMesh
description: "Scales the vector from the closest mesh vertex to each point by a multiplier."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValScaleFromMesh

Scales the vector from the closest mesh vertex to each point by a multiplier.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValScaleFromMesh.png" alt="vScriptValScaleFromMesh node" />
</div>

vScriptValScaleFromMesh takes an array of XYZ points and a mesh. For each point it finds the closest Mesh Points vertex and multiplies the distance to it by Distance Multiplier.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Distance Multiplier | Float | `1` | Multiplier for the distance to the closest vertex. Slider 0 to 2, default 1. |
| Affect X | Float | `1` | X comes from the result when checked (default), otherwise it keeps the input value. |
| Affect Y | Float | `1` | Y comes from the result when checked (default), otherwise it keeps the input value. |
| Affect Z | Float | `1` | Z comes from the result when checked (default), otherwise it keeps the input value. |
| Points | DATATYPE | `—` | Point positions. |

<details>
<summary>+2 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Mesh Points | DATATYPE | `—` | Points of the mesh that the input is compared with. |
| Mesh Faces | DATATYPE | `—` | Optional. Face index lists of the mesh, from the Edges output of vScriptValFromOBJ. Not connected: R is the closest vertex. Connected: the closest point on the triangles. |

</details>

<details>
<summary>Read the full description</summary>

Each point P becomes R + (P - R) * Distance Multiplier, where R is the closest mesh point: the closest vertex, or with Mesh Faces connected the closest point on the triangles. A multiplier of 1 (the default) leaves the points where they are, 0 puts every point on R, and a value above 1 pushes the points away from R along the same line.

A negative value would put the point on the opposite side, but the slider runs from 0 to 2. Affect X, Y and Z are checked by default, and an unchecked axis keeps its input value. If the points or the mesh are empty, the output is empty.

</details>

## Example Connections

<Tabs>
<TabItem value="push-a-grid-away-from-a-loaded-mesh-and-draw" label="Push a grid away from a loaded mesh and draw" default>

```
vScriptValPointsOnGrid.Output -> vScriptValScaleFromMesh.ArrayPoints
vScriptValFromOBJ.Points -> vScriptValScaleFromMesh.MeshPoints
vScriptValScaleFromMesh.Output -> vScriptValCameraProjection.ArrayA
vScriptValCameraProjection.Output -> vScriptValShapeRender.ArrayPoint
Background.Output -> vScriptValShapeRender.Input
```

</TabItem>
<TabItem value="scale-scattered-points" label="Scale scattered points">

```
vScriptValRandom.Output -> vScriptValScaleFromMesh.ArrayPoints
vScriptValFromOBJ.Points -> vScriptValScaleFromMesh.MeshPoints
vScriptValScaleFromMesh.Output -> vScriptValTranslate.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValOffsetByNormal">vScriptValOffsetByNormal</a>
  <a className="node-chip" href="./vScriptValAttractToMesh">vScriptValAttractToMesh</a>
  <a className="node-chip" href="./vScriptValClampToMeshProx">vScriptValClampToMeshProx</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
