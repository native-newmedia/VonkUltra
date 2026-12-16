---
sidebar_position: 19
title: vArrayShapeRender
description: "Draws dots, lines, custom shapes and index numbers at projected points."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayShapeRender

Draws dots, lines, custom shapes and index numbers at projected points.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / Array</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/array/vArrayShapeRender.png" alt="vArrayShapeRender node" />
</div>

Reads a point array and draws dots, connecting lines, custom shapes and index numbers on the Input image.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Use Edge Data | Integer | `0` | When enabled, line connections are drawn using the explicit edge pairs from the ArrayEdge input rather than connecting sequential points. |
| Show Lines | Integer | `0` | Toggles the line layer. When enabled, lines are drawn between points using the Line Width and Line Color settings. |
| Show Dots | Integer | `1` | Toggles the dot layer. Dots are rendered at each point position using Dot Sides, Dot Radius, and Dot Color. |
| Show Custom | Integer | `0` | Toggles the custom shape layer. Renders shapes from the ArrayShape input at each point position. |
| Show Index | Integer | `0` | Renders the array index number at each point position. Useful for debugging pipelines and understanding point ordering. |

<details>
<summary>+52 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Line Width | Float | `0.001` | Stroke width of connecting lines in normalised units. Scale relative to composition size. |
| Dot Line Width | Float | `0.001` | Stroke width of the dot outline when Render Outline Dots is enabled. |
| Connect Text Groups | Integer | `0` | When enabled, line connections are drawn between points within each text group from the ArrayGroups input. |
| Render Outline Lines | Integer | `1` | Enables stroke rendering for the line layer. Disable for a filled-only line appearance. |
| Close Edge Loops | Integer | `1` | Connects the end of each edge loop to its start. |
| Max XY Line Distance | Float | `0.0` | Longest line that is drawn. 0 means no limit. |
| Color | Dropdown | `Default` | Default or Custom color. |
| Red | Float | `0` | Color for the line. |
| Green | Float | `1` | Color for the line. |
| Blue | Float | `1` | Color for the line. |
| Alpha | Float | `1.0` | Color for the line. |
| Hide Default Dots | Integer | `0` | Hides the default circular dot shape at each point, while still allowing custom shapes or lines to render. |
| Render Outline Dots | Integer | `0` | Renders a stroke outline around each dot in addition to the fill. |
| Dot Sides | Integer | `6` | Number of polygon sides for each dot. 3 = triangle, 4 = square, 6 = hexagon, 32+ = circle approximation. |
| Dot Radius | Float | `0.01` | Radius of each dot in normalised units. |
| Dots Scale | Float | `1.0` | Uniform scale multiplier applied to all dots. Animatable for grow/shrink effects. |
| Color | Dropdown | `Default` | Default or Custom color. |
| Red | Float | `1.0` | Color for the line. |
| Green | Float | `0.0` | Color for the line. |
| Blue | Float | `0.5` | Color for the line. |
| Alpha | Float | `1.0` | Color for the line. |
| Render Outline Shape | Integer | `0` | Renders a stroke outline around each custom shape. |
| Render Outline Background | Integer | `1` | Renders an outline around the background area of each shape. |
| Show / Hide Background | Integer | `0` | Show or hide the outline background of the custom shapes. |
| Shape Outline | Float | `0.002` | Outline width of the shapes. |
| Background Outline | Float | `0.002` | Outline width of the background. |
| Shape Scale | Float | `1.0` | Uniform scale multiplier applied to all custom shapes. |
| Color | Dropdown | `Default` | Default or Custom color. |
| Red | Float | `1.0` | Color for the line. |
| Green | Float | `0.9` | Color for the line. |
| Blue | Float | `0.6` | Color for the line. |
| Alpha | Float | `1.0` | Color for the line. |
| Red | Float | `0.079` | Color for the line. |
| Green | Float | `0.079` | Color for the line. |
| Blue | Float | `0.079` | Color for the line. |
| Alpha | Float | `1.0` | Color for the line. |
| Text Size | Float | `0.025` | Size of the index label text rendered at each point when Show Index is enabled. |
| Text Style | Dropdown | `Bold` | Style index for the index label font. |
| Red | Float | `1.0` | Color for the line. |
| Green | Float | `1` | Color for the line. |
| Blue | Float | `1` | Color for the line. |
| Alpha | Float | `1.0` | Color for the line. |
| Filter | Dropdown | `Gaussian` | Filter type for Soft Edge. |
| Soft Edge | Float | `0` | Blur amount for the lines. |
| Line Type | Dropdown | `Solid` | Stroke pattern for connecting lines: Solid, Dashed, Dotted, or Dash-Dot. |
| Join Type | Dropdown | `2.0` | Corner join style where lines meet: Miter, Bevel, or Round. |
| Input | Image | `—` | Background image input. The rendered shapes are composited over this image. Connect a Background node here. |
| Point | Text | `—` | Screen-space 2D point array. Connect the Output of vArrayCameraProjection here. |
| Edge | Text | `—` | Edge connectivity array. Defines explicit point-to-point connections for the line layer. Use with vArrayFromOBJ or vArrayPointsConnect. |
| Custom Shape | ScriptVal | `—` | Custom shape definitions array. Connect vArrayCustom2DShapes or vArrayCustom3DShapes here to render arbitrary polygons at each point. |
| Groups | ScriptVal | `—` | Group membership array for multi-group rendering. Used with font and text-path generators that output group data. |
| Custom Color | ScriptVal | `—` | Per-point colour override array in JSON format. When connected, individual point colours override the global dot/shape colour settings. |

</details>

<details>
<summary>Read the full description</summary>

ShapeRender reads positions from Point and draws them in up to four layers: dots (Dot Sides, Dot Radius, Dots Scale), lines, custom shapes and index numbers. Each layer has its own switch, color and alpha. Lines connect points in order, or use the pairs in Edge when Use Edge Data is on.

Connect Text Groups links points inside each group from the Groups input. Close Edge Loops joins the end of a loop to its start, and Max XY Line Distance skips lines that are too long. Custom Shape draws shapes from Custom Shape at each point, with outline, background outline, scale and alpha controls. Custom Color gives a color for each point.

Line Type, Join Type, Filter and Soft Edge style the lines. Show Index draws the array index at each point, which helps to check the order. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="dots-at-projected-points" label="Dots at projected points" default>

```
vArrayFromOBJ.Points -> vArrayCameraProjection.ArrayA
vArrayFromOBJ.Edges -> vArrayShapeRender.ArrayEdge
vArrayCameraProjection.Output -> vArrayShapeRender.ArrayPoint
Background.Output -> vArrayShapeRender.Input
```

</TabItem>
<TabItem value="custom-polygon-shapes" label="Custom polygon shapes">

```
vArrayPointsOnCircle.Output -> vArrayCameraProjection.ArrayA
vArrayCameraProjection.Output -> vArrayShapeRender.ArrayPoint
vArrayCustom2DShapes.Output -> vArrayShapeRender.ArrayShape
Background.Output -> vArrayShapeRender.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayRenderTextPath">vArrayRenderTextPath</a>
  <a className="node-chip" href="../Shapes/vArrayCustom2DShapes">vArrayCustom2DShapes</a>
  <a className="node-chip" href="./vArrayColor">vArrayColor</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
