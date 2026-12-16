---
sidebar_position: 1
title: vNumberCircleCoordinates
description: "Returns the X and Y position on a circle for a Position value."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vNumberCircleCoordinates

Returns the X and Y position on a circle for a Position value.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / Number</span>
  <span className="node-badge">Number</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/number/vNumberCircleCoordinates.png" alt="vNumberCircleCoordinates node" />
</div>

Outputs one point as text, [[x, y]], from Position and Radius. See the note about the angle.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Position | Float | `0` | Position value that sets the angle. Slider 0 to 1, default 0. |
| Radius | Float | `0` | Radius of the circle. Slider -360 to 360, default 0. |
| Show Input | Integer | `0.0` | Shows or hides the connection points of the controls. Default off. |

<details>
<summary>Read the full description</summary>

NumberCircleCoordinates calculates x = sin(a) x Radius and y = cos(a) x Radius, where the angle a is Position times 360 times math.deg(1), about 20626 per unit of Position. The result is written as a one-point list, [[x, y]].

The angle is passed straight to sin and cos, which expect radians. The registered description says the node gives circle coordinates, and Position runs from 0 to 1 on the slider, so a turn per unit was probably intended. With the current code a Position of 0 gives (0, Radius), and any other Position gives a point on the circle at a very large angle.

Radius defaults to 0, so set it to see a result. Show Input makes the controls connectable.

</details>

## Example Connections

<Tabs>
<TabItem value="position-a-point-on-a-circle" label="Position a point on a circle" default>

```
vNumberCircleCoordinates.Output -> vArrayShapeRender.ArrayPoint
```

</TabItem>
<TabItem value="drive-a-point-list" label="Drive a point list">

```
vNumberCircleCoordinates.Output -> vArrayAppend.in_array
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vNumberDegreeToVector">vNumberDegreeToVector</a>
  <a className="node-chip" href="../../array/Create/vArrayPointsOnCircle">vArrayPointsOnCircle</a>
  <a className="node-chip" href="../Utility/vNumberWave">vNumberWave</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
