---
sidebar_position: 8
title: vScriptValMergeTrim
description: "Concatenate two or more vArrays into a single output — the essential combiner for multi-source point cloud compositions."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValMergeTrim

Concatenate two or more vArrays into a single output — the essential combiner for multi-source point cloud compositions.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValMergeTrim.png" alt="vScriptValMergeTrim node" />
</div>

vScriptValMerge joins multiple vArrays end-to-end into one combined array. Use it to assemble point clouds from different generators — grid, circle, sphere, OBJ — into a single array for a unified render pass.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Which | Integer | `—` | Sets the number of active array inputs to merge. Start at 1 and increase as you add more source arrays. |
| Input 1 | DATATYPE | `—` | First vArray input. Additional inputs (Array2, Array3 etc.) appear as Which increases. |
| Trim Start | Integer | `0` | Entries removed from the start. |
| Trim End | Integer | `0` | Entries removed from the end. |
| Every Nth | Integer | `1` | Keeps one entry out of every N. |

<details>
<summary>+2 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Reverse | Integer | `0.0` | Reverses the order of the result. |
| Input N | DATATYPE | `—` | Array input N. A new input appears when the last one is connected. Up to 64 inputs. |

</details>

<details>
<summary>Read the full description</summary>

vScriptValMerge is the array concatenation node. It takes two or more vArray inputs and appends them sequentially into a single output array. This is the standard method for combining point clouds from different generators — such as a vScriptValPointsOnGrid and a vScriptValPointsOnSphere — into one unified dataset that flows into a single vScriptValShapeRender node.

The Which parameter controls how many inputs are active, and Array Structure Mode determines whether arrays are merged by interleaving values or simple concatenation. Use simple concatenation (mode 0) when combining point clouds from separate generators. Interleaved mode is useful when merging parallel per-element data streams that should stay in sync.

A typical compositional workflow stacks multiple generators, each offset with vScriptValTranslate, then merges them all into a single array before the projection and render steps. This keeps the node graph clean and ensures vScriptValShapeRender only needs a single connection, making parameter changes easier to manage at scale.

</details>

## Example Connections

<Tabs>
<TabItem value="merge-grid-and-circle-into-one-render" label="Merge grid and circle into one render" default>

```
vScriptValPointsOnGrid.Output -> vScriptValTranslate.ArrayA
vScriptValTranslate.Output -> vScriptValMerge.Array1
vScriptValPointsOnCircle.Output -> vScriptValMerge.Array2
vScriptValMerge.Output -> vScriptValCameraProjection.ArrayA
vScriptValCameraProjection.Output -> vScriptValShapeRender.ArrayPoint
```

</TabItem>
<TabItem value="combine-obj-and-sphere" label="Combine OBJ and sphere">

```
vScriptValFromOBJ.Points -> vScriptValMerge.Array1
vScriptValPointsOnSphere.Output -> vScriptValMerge.Array2
vScriptValMerge.Output -> vScriptValCameraProjection.ArrayA
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="../Modify/vScriptValTranslate">vScriptValTranslate</a>
  <a className="node-chip" href="./vScriptValSlicer">vScriptValSlicer</a>
  <a className="node-chip" href="./vScriptValAppend">vScriptValAppend</a>
</div>

{/*
Rendered from content-pipeline record (imported).
*/}
