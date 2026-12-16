---
sidebar_position: 4
title: vNumberWave
description: "Generates a repeating wave value over time."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vNumberWave

Generates a repeating wave value over time.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / Number</span>
  <span className="node-badge">Number</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/number/vNumberWave.png" alt="vNumberWave node" />
</div>

Outputs a number that follows a wave chosen with the Wave control: line, saw, triangle, square, sine or noise. It starts at a chosen frame.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Wave | FuID | `—` | Wave type: Line, Saw, Triangle, Square, Sine or Noise. |
| Start at Frame | Integer | `0` | Frame at which the wave starts. Default 0. |
| Period | Float | `5.0` | Length of one cycle in frames. Default 5. |
| Strength | Float | `1.0` | Multiplier of the wave. Default 1. |
| Delay | Float | `0.0` | Not read by the calculation. Default 0. |

<details>
<summary>+5 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Offset | Float | `—` | Added to the wave. |
| Limit | Float | `0.0` | Stops the wave after Repeat cycles when on. Default off. |
| Repeat | Float | `1.0` | Number of cycles used by Limit. Default 1. |
| Reverse | Float | `0.0` | Flips the sign of the result when on. Default off. |
| Show Input | Integer | `1.0` | Shows or hides the inputs. Default on. |

</details>

<details>
<summary>Read the full description</summary>

NumberWave computes the wave from the time since Start at Frame (default 0). Period (default 5) is the length of one cycle in frames. The wave value is multiplied by Strength (default 1) and Offset is added.

Wave chooses Line, Saw, Triangle, Square, Sine or Noise. Limit on stops the time at Period times Repeat, so the wave ends after Repeat cycles. Reverse flips the sign of the result. The Delay control is shown but not read.

Before the start frame the wave is not calculated, so the output is whatever the last calculation left; on a first render before the start frame this can be empty. Strength and Offset are applied twice in the code.

</details>

## Example Connections

<Tabs>
<TabItem value="animate-a-coordinate" label="Animate a coordinate" default>

```
vNumberWave.Number -> vNumberCircleCoordinates.Position
```

</TabItem>
<TabItem value="shape-the-wave" label="Shape the wave">

```
vNumberWave.Number -> vNumberSchlickBias.value
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vNumberTween">vNumberTween</a>
  <a className="node-chip" href="./vNumberMaterialEasing">vNumberMaterialEasing</a>
  <a className="node-chip" href="./vNumberSmootherStep">vNumberSmootherStep</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
