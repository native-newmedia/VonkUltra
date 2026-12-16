---
sidebar_position: 1
title: vScriptValAlignToMesh
description: "Replaces each point with the normal at, the position of, or a blend toward the closest mesh vertex."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValAlignToMesh

Replaces each point with the normal at, the position of, or a blend toward the closest mesh vertex.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValAlignToMesh.png" alt="vScriptValAlignToMesh node" />
</div>

vScriptValAlignToMesh takes an array of XYZ points and a mesh, and finds the closest Mesh Points vertex for every input point. Output Mode decides whether the node writes the normal estimated there, the vertex position, or a blend between the input and the vertex.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Output Mode | Dropdown | `Normals` | Normals (default), Surface or Blend. Normals writes the normal estimated at the closest vertex, Surface the vertex position and Blend a mix of input and vertex. |
| Normal Length | Float | `1` | Length of the output normal. Minimum 0, slider 0 to 5, default 1. Shown in Normals mode only. |
| Normal Anchor | Dropdown | `Vector` | Vector (default) outputs the normal alone, At Input adds it to the input point and At Surface adds it to the closest vertex. Shown in Normals mode only. |
| Flip Normals | Float | `0` | Reverses the normal. Default off. Shown in Normals mode only. |
| Blend To Surface | Float | `1` | Mix between the input point (0) and the closest vertex (1). Range 0 to 1, default 1. Hidden unless Output Mode is Blend. |

<details>
<summary>+6 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Affect X | Float | `1` | Checked (default): X comes from the result. Unchecked: X keeps the input value. Surface and Blend only. |
| Affect Y | Float | `1` | Checked (default): Y comes from the result. Unchecked: Y keeps the input value. Surface and Blend only. |
| Affect Z | Float | `1` | Checked (default): Z comes from the result. Unchecked: Z keeps the input value. Surface and Blend only. |
| Points | DATATYPE | `—` | Point positions. |
| Mesh Points | DATATYPE | `—` | Points of the mesh that the input is compared with. |
| Mesh Faces | DATATYPE | `—` | Optional. Face index lists of the mesh, from the Edges output of vScriptValFromOBJ. Not connected: the closest vertex is used. Connected: the closest point on the triangles and the face normal. |

</details>

<details>
<summary>Read the full description</summary>

For every input point the node finds the closest point of Mesh Points. Output Mode then writes the normal there (Normals), the position (Surface), or a point between the input and that position (Blend). Without Mesh Faces the closest point is the closest vertex and the normal is fitted to the 8 nearest vertices, pointing away from the center of the mesh.

With Mesh Faces connected the closest point is on the triangles and the normal is the face normal in OBJ winding order, not flipped. In Normals mode the normal is scaled by Normal Length (default 1) and Flip Normals reverses it. Normal Anchor outputs it alone, adds it to the input point or to the surface point.

Affect X, Y and Z apply to Surface and Blend only. Blend To Surface (0 to 1, default 1) is used in Blend mode. If either input is empty, the output is empty.

</details>

## Example Connections

<Tabs>
<TabItem value="align-a-grid-to-a-loaded-mesh-and-draw" label="Align a grid to a loaded mesh and draw" default>

```
vScriptValPointsOnGrid.Output -> vScriptValAlignToMesh.ArrayPoints
vScriptValFromOBJ.Points -> vScriptValAlignToMesh.MeshPoints
vScriptValAlignToMesh.Output -> vScriptValCameraProjection.ArrayA
vScriptValCameraProjection.Output -> vScriptValShapeRender.ArrayPoint
Background.Output -> vScriptValShapeRender.Input
```

</TabItem>
<TabItem value="snap-the-points-to-the-surface" label="Snap the points to the surface">

```
vScriptValPointsOnGrid.Output -> vScriptValAlignToMesh.ArrayPoints
vScriptValFromOBJ.Points -> vScriptValAlignToMesh.MeshPoints
vScriptValAlignToMesh.Output -> vScriptValTranslate.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValAttractToMesh">vScriptValAttractToMesh</a>
  <a className="node-chip" href="./vScriptValProjectOnMesh">vScriptValProjectOnMesh</a>
  <a className="node-chip" href="./vScriptValOffsetByNormal">vScriptValOffsetByNormal</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
