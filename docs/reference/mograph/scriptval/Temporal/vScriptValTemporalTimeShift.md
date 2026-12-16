---
sidebar_position: 6
title: vScriptValTemporalTimeShift
description: "Outputs the input as it was at another frame."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValTemporalTimeShift

Outputs the input as it was at another frame.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValTemporalTimeShift.png" alt="vScriptValTemporalTimeShift node" />
</div>

Reads the input at the current frame plus Frame Offset. The default offset of -1 gives the previous frame.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Frame Offset | Integer | `-1` | Frames to move from the current frame. Default -1. |
| Fallback To Current | Integer | `1` | Uses the current frame when the target has no value. Default on. |
| Input | DATATYPE | `—` | Animated array. |

<details>
<summary>Read the full description</summary>

TemporalTimeShift evaluates the input at the current frame plus Frame Offset and outputs that array. A negative offset reads the past and a positive offset reads the future. The default is -1.

When the target frame has no value, Fallback To Current (default on) outputs the current frame instead. With it off, or when the current frame is also empty, the output is an empty array.

The slider runs from -120 to 120, but any whole number can be typed. The ScriptVal and JSON versions give the same values; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="delay-a-source-by-5-frames" label="Delay a source by 5 frames" default>

```
vScriptValPointsOnGrid.Output -> vScriptValTemporalTimeShift.Input
vScriptValTemporalTimeShift.Output -> vScriptValShapeRender.ArrayPoint
```

</TabItem>
<TabItem value="compare-now-and-then" label="Compare now and then">

```
vScriptValTemporalTimeShift.Output -> vScriptValLogicCompare.ArrayB
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValTemporalDelta">vScriptValTemporalDelta</a>
  <a className="node-chip" href="./vScriptValTemporalTrails">vScriptValTemporalTrails</a>
  <a className="node-chip" href="./vScriptValTemporalSmooth">vScriptValTemporalSmooth</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
