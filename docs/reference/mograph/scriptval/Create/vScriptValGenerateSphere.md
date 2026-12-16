---
sidebar_position: 18
title: vScriptValGenerateSphere
description: "Generate points along latitude circles and longitude lines of a sphere, with trim controls for the poles."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValGenerateSphere

Generate points along latitude circles and longitude lines of a sphere, with trim controls for the poles.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValGenerateSphere.png" alt="vScriptValGenerateSphere node" />
</div>

vScriptValGenerateSphere has no input and outputs an array of XYZ points on circles of latitude and lines of longitude of a sphere around the origin, with the polar axis along Z. Number Lat Lines and Number Lon Lines set how many lines are drawn.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Radius | Float | `0.3` | Radius of the sphere. Default 0.3. |
| Number Lat Lines | Integer | `1` | Number of latitude circles. Minimum 0, default 1. |
| Number Lon Lines | Integer | `1` | Number of longitude lines. Minimum 0, default 1. |
| Trim Top | Float | `0` | Fraction of the 90 degrees from the equator to the north pole that is cut away at the top. Minimum -1, default 0. |
| Trim Bottom | Float | `0` | Fraction of the 90 degrees from the equator to the south pole that is cut away at the bottom. Minimum -1, default 0. |

<details>
<summary>+1 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Include Lon Lines | Integer | `0.0` | When on, the longitude lines are written after the latitude circles. When off, only the circles are written. Default off. |

</details>

<details>
<summary>Read the full description</summary>

Number Lat Lines circles are spaced evenly in latitude between the poles, not including the poles. Each circle has 101 points, from longitude 0 to 360 degrees. A circle at latitude a has the radius Radius * cos(a) and sits at Z = Radius * sin(a), so the polar axis is Z.

Include Lon Lines (default off) adds Number Lon Lines lines spaced evenly in longitude, each running from the south pole to the north pole with up to 101 points. Trim Top and Trim Bottom are fractions of the 90 degrees from the equator to a pole. Points beyond them are left out of both the circles and the lines. With the defaults (Radius 0.3, 1 latitude line, no trim) the output is the 101 points of the equator circle.

</details>

## Example Connections

<Tabs>
<TabItem value="draw-the-sphere-lines" label="Draw the sphere lines" default>

```
vScriptValGenerateSphere.Output -> vScriptValCameraProjection.ArrayA
vScriptValCameraProjection.Output -> vScriptValShapeRender.ArrayPoint
Background.Output -> vScriptValShapeRender.Input
```

</TabItem>
<TabItem value="offset-the-sphere-before-drawing" label="Offset the sphere before drawing">

```
vScriptValGenerateSphere.Output -> vScriptValTranslate.ArrayA
vScriptValTranslate.Output -> vScriptValCameraProjection.ArrayA
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValGeodesicSphere">vScriptValGeodesicSphere</a>
  <a className="node-chip" href="./vScriptValPointsOnSphere">vScriptValPointsOnSphere</a>
  <a className="node-chip" href="./vScriptValTorus">vScriptValTorus</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
