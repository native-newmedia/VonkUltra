---
sidebar_position: 1
title: vNumberSchlickBias
description: "Applies a Schlick gain curve to a value between 0 and 1."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vNumberSchlickBias

Applies a Schlick gain curve to a value between 0 and 1.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / Number</span>
  <span className="node-badge">Number</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/number/vNumberSchlickBias.png" alt="vNumberSchlickBias node" />
</div>

Remaps Value with the Schlick gain function. Only Gain and Value are used in the calculation.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Value | Float | `0` | Input value, meant for 0 to 1. Slider -1 to 1, default 0. |
| Gain | Float | `0.5` | Shape of the curve. 0.5 is a straight line. Slider -1 to 1, default 0.5. |
| Bias | Float | `0.5` | Not used by the calculation. Default 0.5. |
| Show Input | Integer | `0.0` | Shows or hides the connection points of the controls. Default off. |

<details>
<summary>Read the full description</summary>

NumberSchlickBias splits the range at 0.5. Below 0.5 it applies the Schlick bias function to Value times 2 with the Gain control and halves the result. Above it applies the function to the upper half with 1 minus Gain and adds 0.5.

A Gain of 0.5, the default, gives a straight line. Values below 0.5 slow the start and speed up the end, and values above 0.5 do the opposite. Value runs from 0 to 1 for a full curve; the slider shows -1 to 1 but the formula is built for 0 to 1.

The Bias control is shown, but it is not read in the calculation. Its ID is spelled "bais".

</details>

## Example Connections

<Tabs>
<TabItem value="shape-an-animated-value" label="Shape an animated value" default>

```
vNumberWave.Number -> vNumberSchlickBias.value
```

</TabItem>
<TabItem value="curve-into-a-tween" label="Curve into a tween">

```
vNumberSchlickBias.Output -> vNumberTween.NumberEnd
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="../Utility/vNumberMaterialEasing">vNumberMaterialEasing</a>
  <a className="node-chip" href="../Utility/vNumberSmootherStep">vNumberSmootherStep</a>
  <a className="node-chip" href="../Utility/vNumberTween">vNumberTween</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
