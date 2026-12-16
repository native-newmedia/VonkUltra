---
sidebar_position: 8
title: vScriptValMergeTrim
description: "Joins arrays, then trims, thins and optionally reverses the result."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValMergeTrim

Joins arrays, then trims, thins and optionally reverses the result.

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

Concatenates the connected inputs and applies Trim Start, Trim End, Every Nth and Reverse in that order.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Which | Integer | `—` | Number of inputs in use. Minimum 1, grows as inputs are connected. |
| Input 1 | DATATYPE | `—` | First array. More inputs appear as the last one is connected. |
| Trim Start | Integer | `0` | Entries removed from the start. Default 0. |
| Trim End | Integer | `0` | Entries removed from the end. Default 0. |
| Every Nth | Integer | `1` | Keeps one entry out of every N. Minimum 1, default 1. |

<details>
<summary>+2 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Reverse | Integer | `0.0` | Reverses the order of the result. Default off. |
| Input N | DATATYPE | `—` | Array input N. A new input appears when the last one is connected. Up to 64 inputs. |

</details>

<details>
<summary>Read the full description</summary>

MergeTrim joins its inputs in socket order into one array. A new input appears when the last one is connected, up to 64. The joined array is then processed in four steps.

Trim Start removes that many entries from the start and Trim End removes that many from the end (both default 0, slider to 32). Every Nth keeps the first entry and every Nth after it (default 1 keeps all). Reverse flips the order of what is left.

Nested arrays in the inputs are flattened before trimming. Use AppendGroup when no trimming is wanted. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="join-and-drop-the-first-point" label="Join and drop the first point" default>

```
vScriptValPointsOnGrid.Output -> vScriptValMergeTrim.Array1
vScriptValMergeTrim.Output -> vScriptValCameraProjection.ArrayA
```

</TabItem>
<TabItem value="thin-a-list" label="Thin a list">

```
vScriptValMergeTrim.Output -> vScriptValShapeRender.ArrayPoint
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValAppendGroup">vScriptValAppendGroup</a>
  <a className="node-chip" href="./vScriptValSlicer">vScriptValSlicer</a>
  <a className="node-chip" href="./vScriptValReducePoints">vScriptValReducePoints</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
