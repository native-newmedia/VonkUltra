---
sidebar_position: 14
title: vScriptValRenderShapePacker
description: "Fills letter outlines with packed rectangles, polygons or custom shapes and renders them."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValRenderShapePacker

Fills letter outlines with packed rectangles, polygons or custom shapes and renders them.

<div className="node-badge-row">
  <span className="node-badge node-badge--advanced">Advanced</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValRenderShapePacker.png" alt="vScriptValRenderShapePacker node" />
</div>

Takes outline points grouped per letter, fills each outline using one of three grid packing methods and draws the packed shapes on the Input image.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Algorithm | Dropdown | `Simple Grid Fill` | Simple Grid Fill, Ultra Simple Grid Fill, or Multi Size Grid Fill. |
| Global Scale | Float | `0.1` | Overall size. |
| Horizontal Adjustment | Float | `0.0` | Horizontal offset. |
| Vertical Adjustment | Float | `0` | Vertical offset. |
| Grid Size | Integer | `100` | Resolution of the fill grid. |

<details>
<summary>+16 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Resolution | Integer | `5` | Sampling resolution of the fill. |
| Spacing | Integer | `0` | Space between the packed items. |
| Character Spacing | Float | `0.05` | Extra spacing between characters. |
| Select Shape | Dropdown | `Default` | Default, Polygon, or Custom shape. |
| Sides | Integer | `6` | Sides of the polygon. |
| Radius | Float | `0.03` | Radius of the packed shapes. |
| Angle | Float | `0.0` | Rotation of the packed shapes. |
| Select Fill | Dropdown | `Outline` | Outline or Fill. |
| Thickness | Float | `0.02` | Line thickness. |
| Red | Float | `1.0` | Color for the shape. |
| Green | Float | `0.9` | Color for the shape. |
| Blue | Float | `0.6` | Color for the shape. |
| Input | Image | `—` | Image that the result is drawn onto. |
| Data | ScriptVal | `—` | Data to process. |
| Text Groups | ScriptVal | `—` | List with the number of outline points in each letter. |
| Custom Shape | ScriptVal | `—` | Shapes used when Select Shape is Custom. Cells use them in order. |

</details>

<details>
<summary>Read the full description</summary>

RenderShapePacker reads outline points from Data and splits them into letters with Text Groups, a list of point counts, one per letter. Each outline is fitted to a Grid Size grid (default 100) and filled by Algorithm: Simple Grid Fill, Ultra Simple Grid Fill or Multi Size Grid Fill. Resolution (default 5) and Spacing control the cell size and gaps.

Select Shape picks what is drawn in each packed cell: Default (a rectangle), Polygon (Sides default 6, Radius default 0.03, Angle) or Custom (shapes from the Custom Shape input). Select Fill chooses Outline or Fill, with Thickness (default 0.02) for outlines.

Character Spacing (default 0.05) separates letters and Global Scale (default 0.1) sizes the result. Output is the image; OutputData is not set. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="pack-a-word-with-polygons" label="Pack a word with polygons" default>

```
vScriptValFromPolylineMulti.Output -> vScriptValRenderShapePacker.ArrayA
vScriptValRenderShapePacker.Output -> MediaOut1.Input
```

</TabItem>
<TabItem value="custom-cell-shapes" label="Custom cell shapes">

```
vScriptValCustom2DShapes.Output -> vScriptValRenderShapePacker.CustomShape
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValRenderWordPacker">vScriptValRenderWordPacker</a>
  <a className="node-chip" href="./vScriptValRenderGrid">vScriptValRenderGrid</a>
  <a className="node-chip" href="../Shapes/vScriptValCustom2DShapes">vScriptValCustom2DShapes</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
