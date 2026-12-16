---
sidebar_position: 29
title: vArrayMirrorThruMesh
description: "Reflects each point through the closest mesh vertex, by a Blend amount."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayMirrorThruMesh

Reflects each point through the closest mesh vertex, by a Blend amount.

<div className="node-badge-row">
  <span className="node-badge node-badge--advanced">Advanced</span>
  <span className="node-badge">Mograph / Array</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/array/vArrayMirrorThruMesh.png" alt="vArrayMirrorThruMesh node" />
</div>

vArrayMirrorThruMesh takes an array of XYZ points and a mesh, finds the reference point on the mesh for each point, and puts the point on the opposite side of it. Blend sets how far the point moves toward the reflected position.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Mirror Through | Dropdown | `Surface` | Surface (default), Vertex or Face Centroid. Surface and Vertex use the closest Mesh Points vertex. Face Centroid uses the closest average of a vertex and its 7 nearest neighbors. |
| Blend | Float | `1` | Mix between the original (0) and the reflected position (1). Range 0 to 1, default 1. |
| Affect X | Float | `1` | X is reflected when checked (default), otherwise it keeps the input value. |
| Affect Y | Float | `1` | Y is reflected when checked (default), otherwise it keeps the input value. |
| Affect Z | Float | `1` | Z is reflected when checked (default), otherwise it keeps the input value. |

<details>
<summary>+3 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Points | DATATYPE | `—` | Point positions. |
| Mesh Points | DATATYPE | `—` | Points of the mesh that the input is compared with. |
| Mesh Faces | DATATYPE | `—` | Optional. Face index lists of the mesh, from the Edges output of vArrayFromOBJ. Surface uses triangle points and Face Centroid uses triangle centers when connected. |

</details>

<details>
<summary>Read the full description</summary>

For each input point the node finds a reference point R by Mirror Through. Surface uses the closest vertex, or with Mesh Faces connected the closest point on the triangles. Vertex always uses the closest vertex. Face Centroid uses the closest patch point: the average of a vertex and its 7 nearest neighbors, or a triangle center with Mesh Faces. Without Mesh Faces, Surface and Vertex give the same result.

The reflected position is 2 * R - P, and the output is P plus the difference to that position times Blend. Blend runs from 0 to 1 and defaults to 1, which gives the full reflection. Affect X, Y and Z are checked by default, and an unchecked axis keeps the input value.

With no mesh vertices, no points are written and the output is empty.

</details>

## Example Connections

<Tabs>
<TabItem value="reflect-a-grid-through-a-loaded-mesh-and-draw" label="Reflect a grid through a loaded mesh and draw" default>

```
vArrayPointsOnGrid.Output -> vArrayMirrorThruMesh.ArrayPoints
vArrayFromOBJ.Points -> vArrayMirrorThruMesh.MeshPoints
vArrayMirrorThruMesh.Output -> vArrayCameraProjection.ArrayA
vArrayCameraProjection.Output -> vArrayShapeRender.ArrayPoint
Background.Output -> vArrayShapeRender.Input
```

</TabItem>
<TabItem value="reflect-scattered-points" label="Reflect scattered points">

```
vArrayRandom.Output -> vArrayMirrorThruMesh.ArrayPoints
vArrayFromOBJ.Points -> vArrayMirrorThruMesh.MeshPoints
vArrayMirrorThruMesh.Output -> vArrayTranslate.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayMirror">vArrayMirror</a>
  <a className="node-chip" href="./vArrayAttractToMesh">vArrayAttractToMesh</a>
  <a className="node-chip" href="./vArraySnapMeshVertex">vArraySnapMeshVertex</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
