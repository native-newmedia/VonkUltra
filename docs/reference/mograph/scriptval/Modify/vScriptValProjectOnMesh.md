---
sidebar_position: 44
title: vScriptValProjectOnMesh
description: "Moves each point to the closest mesh vertex, with an offset, a blend and a distance limit."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValProjectOnMesh

Moves each point to the closest mesh vertex, with an offset, a blend and a distance limit.

<div className="node-badge-row">
  <span className="node-badge node-badge--advanced">Advanced</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValProjectOnMesh.png" alt="vScriptValProjectOnMesh node" />
</div>

vScriptValProjectOnMesh takes an array of XYZ points and a mesh, and moves each point to the closest Mesh Points vertex plus Surface Offset. Distance Mode can leave far points alone or limit the move.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Surface Offset | Float | `0` | Distance of the target from the vertex. Slider -1 to 1, default 0. |
| Projection Mode | Dropdown | `Closest Surface` | Closest Surface (default), Nearest Vertex or Face Center. All three find the closest vertex. |
| Offset Direction | Dropdown | `Surface Normal` | Surface Normal (default) or World +Y. The direction of the offset. |
| Projection Blend | Float | `1` | Mix between the point (0) and the target (1). Range 0 to 1, default 1. |
| Distance Mode | Dropdown | `No Limit` | No Limit (default), Hard Cutoff or Clamp. How Max Distance is used. |

<details>
<summary>+7 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Max Distance | Float | `0` | Limit for Hard Cutoff and Clamp. Minimum 0, slider 0 to 5, default 0, which switches the limit off. |
| Affect X | Float | `1` | X comes from the result when checked (default), otherwise it keeps the input value. |
| Affect Y | Float | `1` | Y comes from the result when checked (default), otherwise it keeps the input value. |
| Affect Z | Float | `1` | Z comes from the result when checked (default), otherwise it keeps the input value. |
| Points | DATATYPE | `—` | Point positions. |
| Mesh Points | DATATYPE | `—` | Points of the mesh that the input is compared with. |
| Mesh Faces | DATATYPE | `—` | Optional. Face index lists of the mesh, from the Edges output of vScriptValFromOBJ. Needed to make the three Projection Modes differ: not connected, they all give the closest vertex. |

</details>

<details>
<summary>Read the full description</summary>

For each point the node finds a target by Projection Mode. Closest Surface uses the closest point on the triangles, Nearest Vertex the closest vertex, Face Center the closest triangle center (quads are split into triangles). Without Mesh Faces every sample is a single vertex, so the three modes give the same result. The target plus Surface Offset along the normal (Surface Normal) or along +Y (World +Y) is the projected position.

Projection Blend (0 to 1, default 1) mixes between the point and the result. With Max Distance above 0, Hard Cutoff leaves a point where it is if the target is farther away than Max Distance, and Clamp moves it only up to that distance. No Limit ignores Max Distance. Affect X, Y and Z keep unchecked axes. If Points or Mesh Points is empty, the output is empty.

</details>

## Example Connections

<Tabs>
<TabItem value="project-a-grid-onto-a-loaded-mesh-and-draw" label="Project a grid onto a loaded mesh and draw" default>

```
vScriptValPointsOnGrid.Output -> vScriptValProjectOnMesh.ArrayPoints
vScriptValFromOBJ.Points -> vScriptValProjectOnMesh.MeshPoints
vScriptValProjectOnMesh.Output -> vScriptValCameraProjection.ArrayA
vScriptValCameraProjection.Output -> vScriptValShapeRender.ArrayPoint
Background.Output -> vScriptValShapeRender.Input
```

</TabItem>
<TabItem value="project-scattered-points" label="Project scattered points">

```
vScriptValRandom.Output -> vScriptValProjectOnMesh.ArrayPoints
vScriptValFromOBJ.Points -> vScriptValProjectOnMesh.MeshPoints
vScriptValProjectOnMesh.Output -> vScriptValTranslate.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValProject">vScriptValProject</a>
  <a className="node-chip" href="./vScriptValSnapMeshVertex">vScriptValSnapMeshVertex</a>
  <a className="node-chip" href="./vScriptValAttractToMesh">vScriptValAttractToMesh</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
