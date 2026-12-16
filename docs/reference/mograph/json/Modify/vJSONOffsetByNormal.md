---
sidebar_position: 31
title: vJSONOffsetByNormal
description: "Moves each point along the normal estimated at the closest mesh vertex by Offset Distance."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vJSONOffsetByNormal

Moves each point along the normal estimated at the closest mesh vertex by Offset Distance.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / JSON</span>
  <span className="node-badge">JSON</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/json/vJSONOffsetByNormal.png" alt="vJSONOffsetByNormal node" />
</div>

vJSONOffsetByNormal takes an array of XYZ points and a mesh, and adds the normal estimated at the closest mesh vertex times Offset Distance to each point. Offset Distance is the only value that matters, and it defaults to 0.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Offset Distance | Float | `0` | Distance along the normal. Slider -1 to 1, default 0. |
| Affect X | Float | `1` | X is offset when checked (default), otherwise it keeps the input value. |
| Affect Y | Float | `1` | Y is offset when checked (default), otherwise it keeps the input value. |
| Affect Z | Float | `1` | Z is offset when checked (default), otherwise it keeps the input value. |
| Points | DATATYPE | `—` | Point positions. |

<details>
<summary>+2 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Mesh Points | DATATYPE | `—` | Points of the mesh that the input is compared with. |
| Mesh Faces | DATATYPE | `—` | Optional. Face index lists of the mesh, from the Edges output of vJSONFromOBJ. Not connected: normals are estimated at the vertices. Connected: face normals. |

</details>

<details>
<summary>Read the full description</summary>

For every point the node finds the closest mesh point and reads the normal there. Without Mesh Faces that is the closest vertex, and the normal is fitted to the 8 nearest vertices and points away from the center of the mesh. With Mesh Faces connected it is the closest point on the triangles and the face normal in OBJ winding order. The output is the input point plus the normal times Offset Distance.

Offset Distance has a slider from -1 to 1 and defaults to 0, which leaves the points where they are. A negative value moves the points against the normal. Affect X, Y and Z are checked by default; an unchecked axis keeps its input value. If the points or the mesh are empty, the output is empty.

</details>

## Example Connections

<Tabs>
<TabItem value="push-a-grid-away-from-a-loaded-mesh-and-draw" label="Push a grid away from a loaded mesh and draw" default>

```
vJSONPointsOnGrid.Output -> vJSONOffsetByNormal.ArrayPoints
vJSONFromOBJ.Points -> vJSONOffsetByNormal.MeshPoints
vJSONOffsetByNormal.Output -> vJSONCameraProjection.ArrayA
vJSONCameraProjection.Output -> vJSONShapeRender.ArrayPoint
Background.Output -> vJSONShapeRender.Input
```

</TabItem>
<TabItem value="offset-scattered-points" label="Offset scattered points">

```
vJSONScatterOnMesh.Output -> vJSONOffsetByNormal.ArrayPoints
vJSONFromOBJ.Points -> vJSONOffsetByNormal.MeshPoints
vJSONOffsetByNormal.Output -> vJSONTranslate.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vJSONAlignToMesh">vJSONAlignToMesh</a>
  <a className="node-chip" href="./vJSONProjectOnMesh">vJSONProjectOnMesh</a>
  <a className="node-chip" href="./vJSONNoiseOnMesh">vJSONNoiseOnMesh</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
