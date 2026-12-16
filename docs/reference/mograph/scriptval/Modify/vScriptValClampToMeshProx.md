---
sidebar_position: 10
title: vScriptValClampToMeshProx
description: "Moves points that are too far from, or too close to, the mesh vertices to a set distance."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValClampToMeshProx

Moves points that are too far from, or too close to, the mesh vertices to a set distance.

<div className="node-badge-row">
  <span className="node-badge node-badge--advanced">Advanced</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValClampToMeshProx.png" alt="vScriptValClampToMeshProx node" />
</div>

vScriptValClampToMeshProx takes an array of XYZ points and a mesh, and keeps each point at a set distance from its reference on the mesh. Clamp Mode picks whether it moves points outside or inside Max Distance.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Max Distance | Float | `1` | Distance that decides which points are clamped. Minimum 0 in the code, slider 0 to 2, default 1. |
| Clamp Mode | Dropdown | `Outside > Max` | Outside > Max (default) or Inside &lt; Max. |
| Reference | Dropdown | `Surface` | Surface (default), Vertex or Centroid. Surface and Vertex measure to the closest Mesh Points vertex. Centroid measures to the closest average of a vertex and its 7 nearest neighbors. |
| Clamp Blend | Float | `1` | Mix between the original (0) and the clamped position (1). Range 0 to 1, default 1. |
| Distance Offset | Float | `0` | Added to Max Distance for the target distance. Slider -2 to 2, default 0. |

<details>
<summary>+8 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Affect X | Float | `1` | X is clamped when checked (default), otherwise it keeps the input value. |
| Affect Y | Float | `1` | Y is clamped when checked (default), otherwise it keeps the input value. |
| Affect Z | Float | `1` | Z is clamped when checked (default), otherwise it keeps the input value. |
| Preserve Extra Values | Float | `1` | Copies values after the third to the output when on (default). |
| Pass Through If No Mesh | Float | `1` | Outputs the points unchanged when there is no mesh data, if on (default). When off, the output is empty. |
| Points | DATATYPE | `—` | Point positions. |
| Mesh Points | DATATYPE | `—` | Points of the mesh that the input is compared with. |
| Mesh Faces | DATATYPE | `—` | Optional. Face index lists of the mesh, from the Edges output of vScriptValFromOBJ. Surface uses triangle points and Centroid uses triangle centers when connected. Not connected: vertices and neighbor averages. |

</details>

<details>
<summary>Read the full description</summary>

For each point the node finds a reference on the mesh by Reference. Surface uses the closest vertex, or with Mesh Faces connected the closest point on the triangles. Vertex always uses the closest vertex. Centroid uses the closest patch point: the average of a vertex and its 7 nearest neighbors, or a triangle center with Mesh Faces.

Outside > Max moves points whose distance is above Max Distance, Inside &lt; Max moves points below it. They are put on the line from the reference through the point at Max Distance + Distance Offset. Clamp Blend (0 to 1) mixes the original and the clamped position. Affect X, Y and Z keep unchecked axes.

A point on its reference moves along the normal in Surface mode and along +Z otherwise. Preserve Extra Values (on) copies values after the third. With no mesh, Pass Through If No Mesh (on) outputs the points unchanged, otherwise the output is empty.

</details>

## Example Connections

<Tabs>
<TabItem value="keep-a-grid-within-reach-of-a-mesh-and-draw" label="Keep a grid within reach of a mesh and draw" default>

```
vScriptValPointsOnGrid.Output -> vScriptValClampToMeshProx.ArrayPoints
vScriptValFromOBJ.Points -> vScriptValClampToMeshProx.MeshPoints
vScriptValClampToMeshProx.Output -> vScriptValCameraProjection.ArrayA
vScriptValCameraProjection.Output -> vScriptValShapeRender.ArrayPoint
Background.Output -> vScriptValShapeRender.Input
```

</TabItem>
<TabItem value="clamp-scattered-points" label="Clamp scattered points">

```
vScriptValRandom.Output -> vScriptValClampToMeshProx.ArrayPoints
vScriptValFromOBJ.Points -> vScriptValClampToMeshProx.MeshPoints
vScriptValClampToMeshProx.Output -> vScriptValTranslate.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValAttractToMesh">vScriptValAttractToMesh</a>
  <a className="node-chip" href="./vScriptValWeightByMeshProx">vScriptValWeightByMeshProx</a>
  <a className="node-chip" href="./vScriptValSortByMeshProx">vScriptValSortByMeshProx</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
