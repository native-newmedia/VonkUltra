---
sidebar_position: 61
title: vScriptValSortByMeshProx
description: "Sorts points by their distance to the closest mesh vertex, and can pull them toward it."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValSortByMeshProx

Sorts points by their distance to the closest mesh vertex, and can pull them toward it.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValSortByMeshProx.png" alt="vScriptValSortByMeshProx node" />
</div>

vScriptValSortByMeshProx takes an array of XYZ points and a mesh, and outputs the points sorted by their distance to the mesh. Sort Order picks near first or far first.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Proximity To | Dropdown | `Surface` | Surface (default), Vertex or Face Centroid. Surface and Vertex measure to the closest vertex. Face Centroid measures to the closest patch point. |
| Sort Order | Dropdown | `Ascending` | Ascending (default) puts the nearest points first. Descending puts the farthest first. |
| Blend To Target | Float | `0` | Moves each point toward its reference by this share. Range 0 to 1, default 0. |
| Target Offset | Float | `0` | Offset of each written point along the normal, or along the line from the reference. Slider -5 to 5, default 0. |
| Points | DATATYPE | `—` | Point positions. |

<details>
<summary>+2 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Mesh Points | DATATYPE | `—` | Mesh vertices that distances are measured to. |
| Mesh Faces | DATATYPE | `—` | Optional. Face index lists of the mesh, from the Edges output of vScriptValFromOBJ. Surface and Face Centroid use triangles when connected; Vertex stays on the vertices. |

</details>

<details>
<summary>Read the full description</summary>

For each point the node finds the reference on the mesh by Proximity To. Surface uses the closest vertex, or with Mesh Faces connected the closest point on the triangles. Vertex uses the closest vertex. Face Centroid uses the closest patch point: a neighbor average, or a triangle center with Mesh Faces. The points are sorted by the distance to it, nearest first for Ascending (default) or farthest first for Descending.

Equal distances keep their input order. Blend To Target (0 to 1, default 0) mixes each written point toward its reference, and Target Offset (default 0) adds an offset along the normal in Surface mode, or along the line from the reference otherwise. With no mesh data, the points are output in their original order.

</details>

## Example Connections

<Tabs>
<TabItem value="sort-a-grid-by-distance-to-a-loaded-mesh-and-draw" label="Sort a grid by distance to a loaded mesh and draw" default>

```
vScriptValPointsOnGrid.Output -> vScriptValSortByMeshProx.ArrayPoints
vScriptValFromOBJ.Points -> vScriptValSortByMeshProx.MeshPoints
vScriptValSortByMeshProx.Output -> vScriptValCameraProjection.ArrayA
vScriptValCameraProjection.Output -> vScriptValShapeRender.ArrayPoint
Background.Output -> vScriptValShapeRender.Input
```

</TabItem>
<TabItem value="sort-scattered-points" label="Sort scattered points">

```
vScriptValRandom.Output -> vScriptValSortByMeshProx.ArrayPoints
vScriptValFromOBJ.Points -> vScriptValSortByMeshProx.MeshPoints
vScriptValSortByMeshProx.Output -> vScriptValTranslate.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValSortByDistance">vScriptValSortByDistance</a>
  <a className="node-chip" href="./vScriptValWeightByMeshProx">vScriptValWeightByMeshProx</a>
  <a className="node-chip" href="./vScriptValMaskByMesh">vScriptValMaskByMesh</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
