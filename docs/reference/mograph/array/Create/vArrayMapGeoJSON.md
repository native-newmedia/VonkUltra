---
sidebar_position: 32
title: vArrayMapGeoJSON
description: "Project GeoJSON coordinates with the Web Mercator formula into flat XY points, with a group size for each shape."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayMapGeoJSON

Project GeoJSON coordinates with the Web Mercator formula into flat XY points, with a group size for each shape.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / Array</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/array/vArrayMapGeoJSON.png" alt="vArrayMapGeoJSON node" />
</div>

vArrayMapGeoJSON takes GeoJSON text on its GeoJSON socket and outputs an array of XY points on a flat map, together with a Groups output that lists how many points each shape has. Center, zoom, scale and offset place the map.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Auto Fit | Float | `1` | Hidden control. It is read by the node but has no effect. Default on. |
| GeoJSON | Text | `—` | GeoJSON text to project. |
| Map Zoom Width | Float | `1.0` | Width of the projected map, with a height of 1. Range 0.1 to 10, default 1. |
| Center Latitude | Float | `0.0` | Latitude that is placed at the origin, in degrees. Range -90 to 90, default 0. |
| Center Longitude | Float | `0.0` | Longitude that is placed at the origin, in degrees. Range -180 to 180, default 0. |

<details>
<summary>+3 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Scale | Float | `1.0` | Scale around the average point position. The value is multiplied by 1000, so the range 0.001 to 1 gives factors of 1 to 1000. Default 1. |
| Offset X | Float | `0.0` | Distance added to X after scaling. Default 0. |
| Offset Y | Float | `0.0` | Distance added to Y after scaling. Default 0. |

</details>

<details>
<summary>Read the full description</summary>

The node reads a GeoJSON FeatureCollection and collects the coordinates of its Point, Polygon, MultiPolygon, LineString and MultiLineString features. Each ring, line or point is one shape. A plain array of shapes, each a list of [longitude, latitude] pairs, is also accepted. Empty or unreadable text gives an empty output.

Positions use the Web Mercator formula on a map Map Zoom Width wide and 1 high, shifted so Center Longitude and Center Latitude sit at the origin, with Y up. The points are then scaled around their average position by Scale * 1000 and shifted by Offset X and Offset Y, so the default Scale of 1 makes the map 1000 times the projected size. Z is 0. The Groups output lists the point count of each shape.

</details>

## Example Connections

<Tabs>
<TabItem value="draw-the-map-outlines-with-their-groups" label="Draw the map outlines with their groups" default>

```
vArrayMapGeoJSON.Output -> vArrayCameraProjection.ArrayA
vArrayMapGeoJSON.ScriptVal_Groups -> vArrayCameraProjection.ArrayGroups
vArrayCameraProjection.Output -> vArrayShapeRender.ArrayPoint
vArrayCameraProjection.Groups -> vArrayShapeRender.ArrayGroups
Background.Output -> vArrayShapeRender.Input
```

</TabItem>
<TabItem value="offset-the-map-before-drawing" label="Offset the map before drawing">

```
vArrayMapGeoJSON.Output -> vArrayTranslate.ArrayA
vArrayTranslate.Output -> vArrayCameraProjection.ArrayA
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayFromOBJ">vArrayFromOBJ</a>
  <a className="node-chip" href="./vArrayFromXYZ">vArrayFromXYZ</a>
  <a className="node-chip" href="./vArrayFromSpline">vArrayFromSpline</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
