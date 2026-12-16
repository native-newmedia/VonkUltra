---
sidebar_position: 10
title: vScriptValSlicer
description: "Takes a range of an array by index, optionally wrapping around."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValSlicer

Takes a range of an array by index, optionally wrapping around.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValSlicer.png" alt="vScriptValSlicer node" />
</div>

Returns the entries from Start to Stop, both counted from 1, after adding Offset Range to both.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | DATATYPE | `—` | Array to slice. |
| Start | Integer | `1` | First index, counted from 1. Default 1. |
| Stop | Integer | `1` | Last index, counted from 1. Default 1. |
| Offset Range | Integer | `0` | Added to Start and Stop. Default 0. |
| Continuous | Integer | `1.0` | Wraps indexes past the end of the array when on. Default on. |

<details>
<summary>+1 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Show Input | Integer | `1.0` | Shows or hides the connection points of the controls. Default on. |

</details>

<details>
<summary>Read the full description</summary>

Slicer returns the entries from index Start to index Stop, inclusive. Counting starts at 1. Start and Stop default to 1, so the default output is the first entry only. Offset Range is added to both, which moves the window along the array.

With Continuous on (default) an index past the end wraps to the start of the array, so a window can run around a closed shape. With it off, indexes past the end give no entries.

Start is never below 1 and Stop is never below Start. Use MergeTrim to cut by count from each end instead. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="slide-a-window-over-a-ring" label="Slide a window over a ring" default>

```
vScriptValPointsOnCircle.Output -> vScriptValSlicer.Input
vScriptValSlicer.Array -> vScriptValCameraProjection.ArrayA
```

</TabItem>
<TabItem value="first-points-only" label="First points only">

```
vScriptValPointsOnGrid.Output -> vScriptValSlicer.Input
vScriptValSlicer.Array -> vScriptValShapeRender.ArrayPoint
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValMergeTrim">vScriptValMergeTrim</a>
  <a className="node-chip" href="./vScriptValReducePoints">vScriptValReducePoints</a>
  <a className="node-chip" href="./vScriptValAppend">vScriptValAppend</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
