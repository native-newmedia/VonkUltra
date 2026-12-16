---
sidebar_position: 3
title: vScriptValCustomTimeline
description: "Draws a timeline with major and minor ticks, numbers, nodes and a pointer."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValCustomTimeline

Draws a timeline with major and minor ticks, numbers, nodes and a pointer.

<div className="node-badge-row">
  <span className="node-badge node-badge--advanced">Advanced</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValCustomTimeline.png" alt="vScriptValCustomTimeline node" />
</div>

Builds a timeline from lines, tick marks, nodes and optional numbers, and outputs an image and a shape. The pointer can move by itself.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Main Lines Count | Integer | `1.0` | Number of main sections. |
| Main Lines Size | Float | `0.03` | Height of the main tick marks. |
| Small Lines Count | Integer | `5.0` | Small divisions per main section. |
| Small Lines Size | Float | `0.01` | Height of the small tick marks. |
| Timeline Number Spacing | Float | `1.0` | Distance between main tick marks. |

<details>
<summary>+46 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Show Timeline nodes | Float | `0.0` | Draws a polygon at each main tick. |
| Timeline Nodes Sides | Integer | `5.0` | Sides of the node polygon. |
| Timeline Nodes Size | Float | `0.01` | Size of the node polygon. |
| Timeline Nodes Offset | Float | `1.0` | Vertical offset of the nodes. |
| Timeline Nodes Rotation | Float | `0.0` | Rotation of the node polygon in degrees. |
| Show Timeline font | Float | `0.0` | Draws the numbers at the main ticks. |
| Number Start At | Integer | `0` | First number shown. |
| Number Step | Float | `—` | Increment between numbers. |
| Show decimals | Integer | `0.0` | When on, numbers are rounded down to whole values. |
| Font | Text | `—` | Font family of the numbers. |
| Text Style | Text | `—` | Font style of the numbers. |
| Text Size | Float | `0.03` | Size of the numbers. |
| Text Y Offset | Float | `1.0` | Vertical offset of the numbers. |
| Text Rotate | Float | `0.0` | Rotation of the numbers in degrees. |
| Red | Float | `1.0` | Red level of the color group 4. Range 0 to 1. |
| Green | Float | `0.9` | Green level of the color group 4. Range 0 to 1. |
| Blue | Float | `0.6` | Blue level of the color group 4. Range 0 to 1. |
| Thickness | Float | `0.001` | Line thickness. |
| Type | Dropdown | `Solid` | Solid, Dash, Dot, Dash Dot, or Dash Dot Dot. |
| Red | Float | `1.0` | Red level of the color group 1. Range 0 to 1. |
| Green | Float | `0.9` | Green level of the color group 1. Range 0 to 1. |
| Blue | Float | `0.6` | Blue level of the color group 1. Range 0 to 1. |
| Red | Float | `1.0` | Red level of the color group 2. Range 0 to 1. |
| Green | Float | `0.9` | Green level of the color group 2. Range 0 to 1. |
| Blue | Float | `0.6` | Blue level of the color group 2. Range 0 to 1. |
| Red | Float | `1.0` | Red level of the color group 3. Range 0 to 1. |
| Green | Float | `0.9` | Green level of the color group 3. Range 0 to 1. |
| Blue | Float | `0.6` | Blue level of the color group 3. Range 0 to 1. |
| Animation | Dropdown | `None` | None, Auto, or Manual pointer animation. |
| Animation Speed | Float | `0.5` | Pointer speed. Shown for Auto. |
| Animation Offset | Integer | `0` | Pointer position. Shown for Manual. |
| Loop Animation | Integer | `1.0` | Wraps the pointer back to the start. |
| Pointer Shape | Dropdown | `None` | None, Arrow, or Custom. |
| Arrow Y Pos | Float | `0.0` | Vertical position of the pointer. |
| Arrow Rotation | Float | `0.0` | Rotation of the pointer in degrees. |
| Arrow Scale | Float | `1.0` | Scale of the pointer. |
| Red | Float | `1.0` | Red level of the color group 5. Range 0 to 1. |
| Green | Float | `0.9` | Green level of the color group 5. Range 0 to 1. |
| Blue | Float | `0.6` | Blue level of the color group 5. Range 0 to 1. |
| Timeline Rotation | Float | `0` | Rotation of the whole timeline in degrees. |
| Timeline Scale | Float | `1.0` | Scale of the whole timeline. |
| Timeline PosX | Float | `0.0` | Position of the timeline. |
| Timeline PosY | Float | `0.0` | Position of the timeline. |
| Show Input | Integer | `0.0` | Draws over a copy of the input image instead of a transparent image. |
| Input | Image | `—` | Image that the result is drawn onto. |
| Data | DATATYPE | `—` | Data to process. |

</details>

<details>
<summary>Read the full description</summary>

CustomTimeline draws a base line with Main Lines Count major ticks (default 1) and Small Lines Count minor ticks (default 5, minimum 2) between them. Sizes, line Thickness (default 0.001) and line Type (Solid, Dash, Dot, Dash Dot or Dash Dot Dot) are set separately. Colors are set with RGB groups.

Numbers can be shown from Number Start At in steps of Number Step. Timeline Nodes add polygons at the ticks, with Sides, Size, Offset and Rotation. The Animation control is None, Auto or Manual. Auto moves the pointer by Animation Speed, Manual uses Animation Offset, and Loop Animation repeats it. Pointer Shape is None, Arrow or Custom.

The whole timeline can be rotated, scaled and moved. Output draws into the input image or a transparent image. Output Shape holds the shapes. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="timeline-over-a-background" label="Timeline over a background" default>

```
Background.Output -> vScriptValCustomTimeline.Input
vScriptValCustomTimeline.Output -> MediaOut1.Input
```

</TabItem>
<TabItem value="use-the-shape" label="Use the shape">

```
vScriptValCustomTimeline.OutputShape -> vScriptValShapeRender.ArrayShape
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="../ShapeRender/vScriptValShapeRender">vScriptValShapeRender</a>
  <a className="node-chip" href="./vScriptValCustom2DShapes">vScriptValCustom2DShapes</a>
  <a className="node-chip" href="../ShapeRender/vScriptValRenderHistogram">vScriptValRenderHistogram</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
