---
sidebar_position: 1
title: vNumberMaterialEasing
description: "Eases a number with a Material Design 3 curve, forward and reverse."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vNumberMaterialEasing

Eases a number with a Material Design 3 curve, forward and reverse.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / Number</span>
  <span className="node-badge">Number</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/number/vNumberMaterialEasing.png" alt="vNumberMaterialEasing node" />
</div>

Maps Time to a value between Start Value and End Value using one of 20 Material Design easing curves.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Time | Float | `0.0` | Input time. Slider 0 to 1, default 0. |
| Start Offset | Float | `0.0` | Time at which the curve starts. Default 0. |
| Duration | Float | `1.0` | Length of the curve in time units. Default 1. |
| Start Value | Float | `0.0` | Value at the start. Default 0. |
| End Value | Float | `1.0` | Value at the end. Default 1. |

<details>
<summary>+2 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Easing Type | Dropdown | `Emphasized Accelerate` | Curve to use. Default Emphasized Accelerate. |
| Preview Spline | LookUpTable | `—` | Preview of the curve. Read only. |

</details>

<details>
<summary>Read the full description</summary>

NumberMaterialEasing normalizes Time to 0 to 1 using Start Offset and Duration (defaults 0 and 1), eases it with the chosen curve and returns Start Value plus (End Value minus Start Value) times the eased value. Defaults are 0 and 1.

Two outputs are written: Forward Value follows the curve from start to end, and Reverse Value runs from end to start along the same curve. Easing Type picks the curve, from Emphasized Accelerate (default) through Standard, Legacy and the Expressive and Standard spatial and effects sets.

Time is clamped to the duration, so values hold at the ends. A preview of the curve is drawn on the node.

</details>

## Example Connections

<Tabs>
<TabItem value="animate-a-value" label="Animate a value" default>

```
vNumberMaterialEasing.ForwardValue -> vNumberWave.Wave
```

</TabItem>
<TabItem value="reverse-run" label="Reverse run">

```
vNumberMaterialEasing.ReverseValue -> vNumberTween.NumberEnd
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vNumberTween">vNumberTween</a>
  <a className="node-chip" href="../Modify/vNumberSchlickBias">vNumberSchlickBias</a>
  <a className="node-chip" href="./vNumberSmootherStep">vNumberSmootherStep</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
