---
sidebar_position: 3
title: vNumberTween
description: "Tweens a number from a start to an end value with named easing functions."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vNumberTween

Tweens a number from a start to an end value with named easing functions.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / Number</span>
  <span className="node-badge">Number</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/number/vNumberTween.png" alt="vNumberTween node" />
</div>

Animates between NumberStart and NumberEnd with one of 30 ease functions, starting at a chosen frame, with optional hold, return and loops.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| START AT FRAME | Integer | `0` | Frame at which the tween starts. Default 0. |
| Ease Function | Dropdown | `ExpoInOut` | Ease function. Default ExpoInOut. |
| Custom BackOut Strength | Float | `1` | Overshoot of Custom BackOut. Default 1. |
| DURATION | Integer | `50` | Length of one move in frames. Default 50. |
| SPEED | Float | `1` | Time scale. Default 1. |

<details>
<summary>+8 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Activate BACK TO | Integer | `0.0` | Moves on to NumberAfter after a hold. Default off. |
| BACK TO DELAY TIME | Integer | `20` | Hold time before the return. Default 20. |
| NumberStart | Float | `0` | Start value. Default 0. |
| NumberEnd | Float | `0` | End value. Default 0. |
| NumberAfter | Float | `0` | Value after the return. Default 0. |
| Do Loops | Integer | `1.0` | Repeats the sequence. Default on. |
| Number of Loops | Integer | `1` | Number of loops. Default 1. |
| Show Input | Integer | `1.0` | Shows or hides the inputs. Default on. |

</details>

<details>
<summary>Read the full description</summary>

NumberTween moves a value from NumberStart to NumberEnd over Duration (default 50) after START AT FRAME (default 0). Ease Function picks the curve: linear, quad, cubic, quart, quint, expo, sine, circ, back, elastic in, out and in-out forms, plus Custom BackOut and Jitter. The default entry is the 16th (ExpoInOut).

Activate BACK TO continues from NumberEnd to NumberAfter after a hold of BACK TO DELAY TIME (default 20). Do Loops and Number of Loops repeat the sequence. SPEED scales the time step, default 1. The animation is replayed from the start for every requested frame.

The output is one number. Custom BackOut Strength sets the overshoot of that curve. Jitter adds random noise, so it changes between renders.

</details>

## Example Connections

<Tabs>
<TabItem value="animate-a-point-coordinate" label="Animate a point coordinate" default>

```
vNumberTween.Number -> vNumberCircleCoordinates.Position
```

</TabItem>
<TabItem value="return-to-a-rest-value" label="Return to a rest value">

```
vNumberTween.Number -> vNumberSmootherStep.Weight
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vNumberMaterialEasing">vNumberMaterialEasing</a>
  <a className="node-chip" href="./vNumberWave">vNumberWave</a>
  <a className="node-chip" href="../Modify/vNumberSchlickBias">vNumberSchlickBias</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
