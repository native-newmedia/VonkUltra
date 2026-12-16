---
sidebar_position: 1
title: vArrayAppend
description: "Repeats an array a set number of times and joins the copies."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayAppend

Repeats an array a set number of times and joins the copies.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / Array</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/array/vArrayAppend.png" alt="vArrayAppend node" />
</div>

Outputs the input array Number times in a row. Number is 1 by default, so the output equals the input until it is raised.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Number | Integer | `1` | Number of copies. Minimum 1, default 1, slider to 100. |
| Show Input | Integer | `0.0` | Shows or hides the connection point of Number. Default off. |
| Input | DATATYPE | `—` | Array to repeat. |

<details>
<summary>Read the full description</summary>

Append takes the input array and writes its elements to the output Number times, one copy after the other. Number has a minimum of 1, a default of 1 and a slider up to 100.

The output is Number times as long as the input. Entries are copied as they are, so points stay points. An empty input stays empty.

Use it to repeat a pattern before a node that works on the whole list, for example repeating a short list of colors or offsets over many points. Show Input makes Number connectable. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="repeat-a-short-list" label="Repeat a short list" default>

```
vArrayList.Output -> vArrayAppend.Input
vArrayAppend.Output -> vArrayLogicCount.Input
```

</TabItem>
<TabItem value="tile-a-pattern" label="Tile a pattern">

```
vArrayPointsOnCircle.Output -> vArrayAppend.Input
vArrayAppend.Output -> vArrayCameraProjection.ArrayA
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayAppendGroup">vArrayAppendGroup</a>
  <a className="node-chip" href="./vArrayMergeTrim">vArrayMergeTrim</a>
  <a className="node-chip" href="./vArraySlicer">vArraySlicer</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
