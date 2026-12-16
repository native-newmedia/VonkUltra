---
sidebar_position: 2
title: vArrayAppendGroup
description: "Joins several arrays one after another."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayAppendGroup

Joins several arrays one after another.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / Array</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/array/vArrayAppendGroup.png" alt="vArrayAppendGroup node" />
</div>

Concatenates the connected inputs in order. A new input appears when the last one is connected.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Which | Integer | `—` | Number of inputs in use. Minimum 1, grows as inputs are connected. |
| Input 1 | DATATYPE | `—` | First array. More inputs appear as the last one is connected. |
| Show Input | Integer | `1` | Shows or hides the input connection points. Default on. |
| Input N | DATATYPE | `—` | Array input N. A new input appears when the last one is connected. Up to 64 inputs. |

<details>
<summary>Read the full description</summary>

AppendGroup writes the elements of Input 1, then Input 2, and so on, into one output array. Inputs that are not connected are skipped.

The node starts with one input. Connecting the last visible input adds another, up to 64. Which holds the number of inputs and cannot go below 1.

Entries are copied as they are, so points stay points. Use MergeTrim instead when the joined array should also be trimmed, thinned or reversed. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="join-a-grid-and-a-circle" label="Join a grid and a circle" default>

```
vArrayPointsOnGrid.Output -> vArrayAppendGroup.Array1
vArrayPointsOnCircle.Output -> vArrayAppendGroup.Array1
vArrayAppendGroup.Output -> vArrayCameraProjection.ArrayA
```

</TabItem>
<TabItem value="join-before-rendering" label="Join before rendering">

```
vArrayAppendGroup.Output -> vArrayShapeRender.ArrayPoint
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayMergeTrim">vArrayMergeTrim</a>
  <a className="node-chip" href="./vArrayAppend">vArrayAppend</a>
  <a className="node-chip" href="./vArrayMergeOBJ">vArrayMergeOBJ</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
