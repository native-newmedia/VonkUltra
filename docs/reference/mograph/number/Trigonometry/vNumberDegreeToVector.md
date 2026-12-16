---
sidebar_position: 2
title: vNumberDegreeToVector
description: "Returns a direction vector (x, y) for an angle."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vNumberDegreeToVector

Returns a direction vector (x, y) for an angle.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / Number</span>
  <span className="node-badge">Number</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/number/vNumberDegreeToVector.png" alt="vNumberDegreeToVector node" />
</div>

Outputs one vector as text, [[x, y]], where x is the negative sine and y the cosine of the converted angle. See the note about the angle.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Degree | Float | `0` | Angle input. Slider -360 to 360, default 0. |
| Show Input | Integer | `0.0` | Shows or hides the connection point of Degree. Default off. |

<details>
<summary>Read the full description</summary>

NumberDegreeToVector converts Degree with math.deg and then uses the result as the angle in x = -sin(a) and y = cos(a). The vector is written as a one-point list, [[x, y]], and has a length of 1.

math.deg multiplies by about 57.2958, and sin and cos expect radians, so the angle is not turned into radians first. Degree 0 gives (0, 1), pointing up. The registered description says the vector is based on an angle in degrees, which suggests math.rad was intended.

Degree has a slider from -360 to 360 and accepts any number. Show Input makes it connectable.

</details>

## Example Connections

<Tabs>
<TabItem value="direction-as-a-point" label="Direction as a point" default>

```
vNumberDegreeToVector.Output -> vArrayShapeRender.ArrayPoint
```

</TabItem>
<TabItem value="direction-into-a-list" label="Direction into a list">

```
vNumberDegreeToVector.Output -> vArrayAppend.in_array
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vNumberCircleCoordinates">vNumberCircleCoordinates</a>
  <a className="node-chip" href="../Utility/vNumberWave">vNumberWave</a>
  <a className="node-chip" href="../Utility/vNumberTween">vNumberTween</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
