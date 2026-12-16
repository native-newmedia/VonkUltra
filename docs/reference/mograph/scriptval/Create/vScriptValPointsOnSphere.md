---
sidebar_position: 44
title: vScriptValPointsOnSphere
description: "Generate points on a sphere with a Fibonacci spiral layout or a random layout with three distributions."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValPointsOnSphere

Generate points on a sphere with a Fibonacci spiral layout or a random layout with three distributions.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValPointsOnSphere.png" alt="vScriptValPointsOnSphere node" />
</div>

vScriptValPointsOnSphere has no input and outputs an array of XYZ points around the origin. Create chooses between a Fibonacci sphere and a random Custom sphere, and the controls shown change with the choice.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Create | Dropdown | `Fibonacci Sphere` | Chooses the Fibonacci Sphere or the Custom Sphere layout. Changing it shows the controls of that layout. Default Fibonacci Sphere. |
| Amount of points | Integer | `100` | Number of points. Minimum 2, default 100. |
| Sphere size | Float | `0.3` | Radius of the sphere. Default 0.3. |
| Random distance | Float | `0` | Custom Sphere only, hidden in Fibonacci mode. Random amount up to this value that is taken off the start distance of each point. Default 0. |
| Random seed | Float | `0` | Custom Sphere uses it to seed the random layout. Hidden in Fibonacci mode, where it still seeds the random distances. Default 0. |

<details>
<summary>+6 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Distribution | Dropdown | `Uniform` | Custom Sphere only. Uniform, Poles or Half. Controls how the random rotation is drawn. Default Uniform. |
| Trim Top | Float | `1` | Upper limit for Y before scaling, on the control labelled Trim Top in the Array and ScriptVal tools (default 1). In the JSON tool this ID belongs to the control labelled Trim Bottom, the lower limit (default -1). |
| Trim Bottom | Float | `-1` | Lower limit for Y before scaling, on the control labelled Trim Bottom in the ScriptVal tool (default -1). In the JSON tool this ID belongs to the control labelled Trim Top, the upper limit (default 1). |
| Random Distance | Dropdown | `False` | Fibonacci Sphere only. True adds a second point at a random distance for every point. Default False. |
| Scale Factor | Float | `1` | Hidden control. Multiplier applied to all points in Custom Sphere mode. Default 1. |
| Rotate Factor | Float | `0` | Hidden control. It is not used in the calculation. Default 0. |

</details>

<details>
<summary>Read the full description</summary>

In Fibonacci Sphere mode, point i of n has Y = 1 - 2 * i / (n - 1), a horizontal radius of sqrt(1 - Y * Y) and the angle i * pi * (sqrt(5) - 1) around the Y axis, with X = cos(angle) * radius and Z = sin(angle) * radius. All three are multiplied by Sphere size. The points follow a spiral from the top (Y = +1) to the bottom.

Trim Top is the upper limit and Trim Bottom the lower limit for the unscaled Y (defaults 1 and -1, so nothing changes). A point outside the limits keeps its X and Z and gets Y set to the limit, so it is flattened and not removed. Random Distance adds a second point on the same ray at a random distance up to Sphere size.

In Custom Sphere mode the node writes Amount of points random points. Distribution picks how the random rotation is drawn, and Random seed makes the layout repeatable.

</details>

## Example Connections

<Tabs>
<TabItem value="draw-the-sphere-points" label="Draw the sphere points" default>

```
vScriptValPointsOnSphere.Output -> vScriptValCameraProjection.ArrayA
vScriptValCameraProjection.Output -> vScriptValShapeRender.ArrayPoint
Background.Output -> vScriptValShapeRender.Input
```

</TabItem>
<TabItem value="offset-the-points-before-drawing" label="Offset the points before drawing">

```
vScriptValPointsOnSphere.Output -> vScriptValTranslate.ArrayA
vScriptValTranslate.Output -> vScriptValCameraProjection.ArrayA
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValGeodesicSphere">vScriptValGeodesicSphere</a>
  <a className="node-chip" href="./vScriptValGenerateSphere">vScriptValGenerateSphere</a>
  <a className="node-chip" href="./vScriptValNoise">vScriptValNoise</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
