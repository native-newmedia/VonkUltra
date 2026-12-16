---
sidebar_position: 29
title: vArrayList
description: "Create an array from values typed in one by one, packed as X, X Y or X Y Z."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayList

Create an array from values typed in one by one, packed as X, X Y or X Y Z.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / Array</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/array/vArrayList.png" alt="vArrayList node" />
</div>

vArrayList has no input and outputs an array built from up to 24 number controls. Array Length chooses how many of them are used, and Pack To groups them into entries of one, two or three values.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Array Length | Integer | `1` | Number of value controls that are read. Range 0 to 24, default 1. Rounded down to an even number for X Y and to a multiple of 3 for X Y Z. |
| Pack To: | Dropdown | `X` | Number of values in each entry, X, X Y or X Y Z. Default X. |
| [ N ] | Float | `0` | Value N of the list. Slider -1 to 1, default 0. Only the first Array Length values are read. Up to 24. |
| Reverse Array | Integer | `0.0` | Reverses the order of the entries. Default off. |
| Show Input | Integer | `1.0` | Shows or hides a connection point on the Array Length control. Default on. |

<details>
<summary>Read the full description</summary>

The node creates 24 number controls named [ 1 ] to [ 24 ]. Array Length sets how many of them are read, from 0 up to 24. The values are packed in order into entries of the size chosen by Pack To.

Pack To also trims the count. With X Y, Array Length is rounded down to an even number, and with X Y Z it is rounded down to a multiple of 3, so every entry is complete. The control labels change to show which axis each one feeds, for example [ 1 ] - X, [ 2 ] - Y, [ 3 ] - Z.

With Reverse Array on, the order of the entries is reversed. The values inside each entry keep their order. Show Input is on by default and shows a connection point on the Array Length control.

Each value control can be animated or connected to another node. The defaults are Array Length 1, Pack To X and every value 0, so the node outputs one entry holding the value 0.

</details>

## Example Connections

<Tabs>
<TabItem value="draw-the-entries-as-points-with-pack-to-set-to-x-y-z" label="Draw the entries as points, with Pack To set to X Y Z" default>

```
vArrayList.Output -> vArrayCameraProjection.ArrayA
vArrayCameraProjection.Output -> vArrayShapeRender.ArrayPoint
Background.Output -> vArrayShapeRender.Input
```

</TabItem>
<TabItem value="offset-the-points-before-drawing" label="Offset the points before drawing">

```
vArrayList.Output -> vArrayTranslate.ArrayA
vArrayTranslate.Output -> vArrayCameraProjection.ArrayA
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayCreateRange">vArrayCreateRange</a>
  <a className="node-chip" href="./vArrayRandom">vArrayRandom</a>
  <a className="node-chip" href="./vArrayMinMax">vArrayMinMax</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
