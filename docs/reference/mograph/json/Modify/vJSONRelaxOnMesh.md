---
sidebar_position: 47
title: vJSONRelaxOnMesh
description: "Moves each point toward the average of its 6 nearest points, then snaps it to the closest mesh vertex."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vJSONRelaxOnMesh

Moves each point toward the average of its 6 nearest points, then snaps it to the closest mesh vertex.

<div className="node-badge-row">
  <span className="node-badge node-badge--advanced">Advanced</span>
  <span className="node-badge">Mograph / JSON</span>
  <span className="node-badge">JSON</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/json/vJSONRelaxOnMesh.png" alt="vJSONRelaxOnMesh node" />
</div>

vJSONRelaxOnMesh takes an array of XYZ points and a mesh, and repeats a smoothing pass Relax Iterations times. Relax Strength sets how far each point moves in a pass.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Surface Offset | Float | `0` | Distance from the vertex along its estimated normal. Slider -1 to 1, default 0. |
| Relax Iterations | Integer | `10` | Number of passes. Minimum 1, slider 1 to 100, default 10. |
| Relax Strength | Float | `0.5` | How far a point moves toward the average of its neighbors in a pass. Range 0 to 1, default 0.5. |
| Affect X | Float | `1` | X comes from the result when checked (default), otherwise it keeps the input value. |
| Affect Y | Float | `1` | Y comes from the result when checked (default), otherwise it keeps the input value. |

<details>
<summary>+4 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Affect Z | Float | `1` | Z comes from the result when checked (default), otherwise it keeps the input value. |
| Points | DATATYPE | `—` | Point positions. |
| Mesh Points | DATATYPE | `—` | Points of the mesh that the input is compared with. |
| Mesh Faces | DATATYPE | `—` | Optional. Face index lists of the mesh, from the Edges output of vJSONFromOBJ. Not connected: each pass ends on the closest vertex. Connected: on the closest point of the triangles. |

</details>

<details>
<summary>Read the full description</summary>

In each pass every point finds its 6 nearest other points and moves toward their average by Relax Strength (0 to 1, default 0.5). The moved point is then replaced by the closest mesh point, plus Surface Offset along the normal there. Relax Iterations (default 10) is the number of passes. The mesh point is the closest vertex, or with Mesh Faces connected the closest point on the triangles.

This pulls points toward their neighbors and does not push them apart. Without Mesh Faces the points lie on mesh vertices after the last pass, so points can share a vertex. Affect X, Y and Z keep unchecked axes. If Points or Mesh Points is empty, the output is empty.

</details>

## Example Connections

<Tabs>
<TabItem value="relax-scattered-points-on-a-loaded-mesh-and-draw" label="Relax scattered points on a loaded mesh and draw" default>

```
vJSONRandom.Output -> vJSONRelaxOnMesh.ArrayPoints
vJSONFromOBJ.Points -> vJSONRelaxOnMesh.MeshPoints
vJSONRelaxOnMesh.Output -> vJSONCameraProjection.ArrayA
vJSONCameraProjection.Output -> vJSONShapeRender.ArrayPoint
Background.Output -> vJSONShapeRender.Input
```

</TabItem>
<TabItem value="relax-mesh-scatter" label="Relax mesh scatter">

```
vJSONScatterOnMesh.Output -> vJSONRelaxOnMesh.ArrayPoints
vJSONFromOBJ.Points -> vJSONRelaxOnMesh.MeshPoints
vJSONRelaxOnMesh.Output -> vJSONTranslate.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="../Create/vJSONRelaxScatterOnMesh">vJSONRelaxScatterOnMesh</a>
  <a className="node-chip" href="./vJSONFuseClosePoints">vJSONFuseClosePoints</a>
  <a className="node-chip" href="./vJSONJitterOnMesh">vJSONJitterOnMesh</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
