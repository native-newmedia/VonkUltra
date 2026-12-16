---
sidebar_position: 2
title: vScriptValCustom3DShapes
description: "Creates a cube, tetrahedron, octahedron, dodecahedron or sphere as a flat shape."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValCustom3DShapes

Creates a cube, tetrahedron, octahedron, dodecahedron or sphere as a flat shape.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValCustom3DShapes.png" alt="vScriptValCustom3DShapes node" />
</div>

Builds one solid, scales, rotates and moves it, and outputs it as a ScriptVal shape table.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Shape Selector | Dropdown | `Cube` | None, Cube, Tetrahedron, Octahedron, Dodecahedron, or Sphere. |
| X Offset | Float | `—` | Moves the shape along X. Default 0. |
| Y Offset | Float | `—` | Moves the shape along X and Y. |
| Z Offset | Float | `—` | Moves the shape along Z. Default 0. |
| X Rotation | Float | `—` | Rotation about X in degrees. Default 0. |

<details>
<summary>+6 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Y Rotation | Float | `—` | Rotation about Y in degrees. Default 0. |
| Z Rotation | Float | `—` | Rotates the shape. |
| XY Scale | Float | `1.0` | Uniform scale. |
| Sphere Detail Level | Integer | `1.0` | Number of subdivisions of the sphere. |
| Input | DATATYPE | `—` | Data to process. |
| Show Input | Integer | `0.0` | Shows the transform input sockets on the node. |

</details>

<details>
<summary>Read the full description</summary>

Custom3DShapes builds the solid chosen with Shape Selector: None, Cube, Tetrahedron, Octahedron, Dodecahedron or Sphere. Each face becomes a closed outline, and the shape holds all faces.

XY Scale (default 1) and the X, Y and Z rotations in degrees are applied to the vertices. The faces are drawn using X and Y only, so Z does not change the outline except through rotation. The Sphere is an icosahedron subdivided Sphere Detail Level times (default 1, up to 4).

A fixed scale of 0.1 in X and Y is applied after the solid is built, then the offsets move the result. Use None for an empty shape. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="solids-at-points" label="Solids at points" default>

```
vScriptValPointsOnCircle.Output -> vScriptValCameraProjection.ArrayA
vScriptValCameraProjection.Output -> vScriptValShapeRender.ArrayPoint
vScriptValCustom3DShapes.Output -> vScriptValShapeRender.ArrayShape
Background.Output -> vScriptValShapeRender.Input
```

</TabItem>
<TabItem value="wireframe-look" label="Wireframe look">

```
vScriptValCustom3DShapes.Output -> vScriptValShapeRender.ArrayShape
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValCustom2DShapes">vScriptValCustom2DShapes</a>
  <a className="node-chip" href="../ShapeRender/vScriptValShapeRender">vScriptValShapeRender</a>
  <a className="node-chip" href="../ShapeRender/vScriptValRenderMesh">vScriptValRenderMesh</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
