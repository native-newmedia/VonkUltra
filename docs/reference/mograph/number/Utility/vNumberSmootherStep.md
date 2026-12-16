---
sidebar_position: 2
title: vNumberSmootherStep
description: "Smoothly interpolates a Weight between Min and Max."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vNumberSmootherStep

Smoothly interpolates a Weight between Min and Max.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / Number</span>
  <span className="node-badge">Number</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/number/vNumberSmootherStep.png" alt="vNumberSmootherStep node" />
</div>

Applies the 6x^5 - 15x^4 + 10x^3 smoother step to (Weight - Min) / (Max - Min), clamped to 0 to 1, and multiplies by (Max - Min).

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Min | Float | `0` | Lower limit. Slider -1 to 1, default 0. |
| Max | Float | `0` | Upper limit. Slider -1 to 1, default 0. |
| Weight | Float | `0` | Value to interpolate. Slider -1 to 1, default 0. |
| Show Input | Integer | `0.0` | Shows or hides the connection points of the controls. Default off. |

<details>
<summary>Read the full description</summary>

NumberSmootherStep clamps (Weight - Min) / (Max - Min) to the range 0 to 1 and applies the smoother step polynomial, which has zero slope and curvature at both ends. The result is multiplied by Max minus Min.

The output therefore runs from 0 to Max minus Min, not from Min to Max. With Min of 0 the two are the same. Min, Max and Weight all default to 0, and Min equal to Max divides by zero, so set Max above Min (the defaults are equal).

Show Input makes the controls connectable. The result is returned as a single Fusion number.

</details>

## Example Connections

<Tabs>
<TabItem value="smooth-a-ramp" label="Smooth a ramp" default>

```
vNumberWave.Number -> vNumberSmootherStep.Weight
```

</TabItem>
<TabItem value="smooth-to-a-tween" label="Smooth to a tween">

```
vNumberSmootherStep.Output -> vNumberTween.NumberEnd
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="../Modify/vNumberSchlickBias">vNumberSchlickBias</a>
  <a className="node-chip" href="./vNumberMaterialEasing">vNumberMaterialEasing</a>
  <a className="node-chip" href="./vNumberTween">vNumberTween</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
