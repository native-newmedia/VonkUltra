---
sidebar_position: 7
title: vScriptValMergeOBJ
description: "Merges two OBJ meshes, with edges, UVs and an optional matrix for each."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValMergeOBJ

Merges two OBJ meshes, with edges, UVs and an optional matrix for each.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValMergeOBJ.png" alt="vScriptValMergeOBJ node" />
</div>

Joins the points, edges, UVs and UV edges of mesh 1 and mesh 2. Edge indices of mesh 2 are shifted by the point count of mesh 1.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Points 1 | DATATYPE | `—` | Points of mesh 1. |
| Edges 1 | DATATYPE | `—` | Edges of mesh 1. |
| UVs 1 | ScriptVal | `—` | UVs of mesh 1. |
| UV Edges 1 | ScriptVal | `—` | UV edges of mesh 1. |
| Matrix 1 | Text | `—` | Matrix applied to the points of mesh 1. Identity when not connected. |

<details>
<summary>+5 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Points 2 | DATATYPE | `—` | Points of mesh 2. |
| Edges 2 | DATATYPE | `—` | Edges of mesh 2. Indices are shifted by the point count of mesh 1. |
| UVs 2 | ScriptVal | `—` | UVs of mesh 2. |
| UV Edges 2 | ScriptVal | `—` | UV edges of mesh 2. |
| Matrix 2 | Text | `—` | Matrix applied to the points of mesh 2. Identity when not connected. |

</details>

<details>
<summary>Read the full description</summary>

MergeOBJ concatenates the points of Points 1 and Points 2. Each set can first be transformed by its own Matrix input. Without a matrix connected, the identity is used.

Edges 2 indices are increased by the number of points in mesh 1, so the second mesh keeps its own vertices. Edges 1 are copied as they are. UVs and UV Edges are merged the same way, using the UV count of mesh 1 as the shift.

The node has four outputs: OutputPoints, OutputEdges, OutputUVs and OutputUVEdges. The matrices apply to the points only. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="merge-two-obj-files" label="Merge two OBJ files" default>

```
vScriptValFromOBJ.Points -> vScriptValMergeOBJ.Points1
vScriptValFromOBJ.Edges -> vScriptValMergeOBJ.Edges1
vScriptValMergeOBJ.OutputPoints -> vScriptValCameraProjection.ArrayA
```

</TabItem>
<TabItem value="place-the-second-mesh" label="Place the second mesh">

```
vScriptValMergeOBJ.OutputPoints -> vScriptValReducePoints.ArrayA
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="../Create/vScriptValFromOBJ">vScriptValFromOBJ</a>
  <a className="node-chip" href="../Temporal/vScriptValAccumulatorOBJ">vScriptValAccumulatorOBJ</a>
  <a className="node-chip" href="../ShapeRender/vScriptValRenderMesh">vScriptValRenderMesh</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
