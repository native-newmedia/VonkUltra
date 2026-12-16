---
sidebar_position: 5
title: vArrayRenderAssetSVG
description: "Exports a vGeometry mesh as an SVG wireframe file."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayRenderAssetSVG

Exports a vGeometry mesh as an SVG wireframe file.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / Array</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/array/vArrayRenderAssetSVG.png" alt="vArrayRenderAssetSVG node" />
</div>

Projects a vGeometry mesh with the RenderAsset camera and writes the lines, dots and index numbers to an SVG file.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| View Mode | Dropdown | `Geometry` | Geometry or UV Snapshot. |
| Show Bounding Box | Integer | `0` | Draws the bounding box of the model. |
| SVG File | Text | `—` | Output SVG file. |
| Field of View | Float | `90.0` | Perspective field of view in degrees. |
| Screen aspect ratio | Float | `16 / 9` | Aspect ratio used by the perspective projection. Default 16:9. |

<details>
<summary>+47 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Near clipping plane | Float | `0.1` | Nearest distance that is drawn. Default 0.1. |
| Far clipping plane | Float | `1000` | Farthest distance that is drawn. Default 1000. |
| Use Edge Data | Integer | `1` | Draws the edge list instead of connecting points in order. |
| Show Lines | Integer | `1` | Draws the lines. |
| Show Per-Object Color | Integer | `0.0` | Uses the color stored with each object. |
| Show Dots | Integer | `1` | Draws a dot at each point. |
| Show Index | Integer | `0` | Draws the index number at each point. |
| Line Width | Float | `0.005` | Width of the lines. |
| Dot Radius | Float | `0.0025` | Radius of the dots. |
| Red | Float | `0.466` | Color for the line. |
| Green | Float | `0.847` | Color for the line. |
| Blue | Float | `0.588` | Color for the line. |
| Alpha | Float | `1.0` | Color for the line. |
| Dot Sides | Integer | `4` | Number of sides of each dot. |
| Dot Width | Float | `0.0` | Outline width of the dots. |
| Hide Default Dots | Integer | `0` | Hides the built-in dots. |
| Hide Custom Dots | Integer | `0` | Hides the custom dot shapes. |
| Render Outline Dots | Integer | `0` | Draws the dots as outlines. |
| Scale Dots | Float | `1` | Scales the dots. |
| Red | Float | `1.0` | Color for the line. |
| Green | Float | `1.0` | Color for the line. |
| Blue | Float | `0.56` | Color for the line. |
| Alpha | Float | `1.0` | Color for the line. |
| Text Size | Float | `0.02` | Size of the index text. |
| Text Style | Dropdown | `Bold` | Regular or Bold. |
| Red | Float | `1.0` | Color for the line. |
| Green | Float | `1` | Color for the line. |
| Blue | Float | `1` | Color for the line. |
| Alpha | Float | `1.0` | Color for the line. |
| Fade Color | Float | `0.1` | Fades the color with distance. |
| Filter | Dropdown | `Gaussian` | Filter type for Soft Edge. Default 3. |
| Soft Edge | Float | `0` | Blur amount for the drawn lines. Default 0. |
| Line Type | Dropdown | `Solid` | Solid, Dash, Dot, Dash Dot, or Dash Dot Dot. |
| Join Type | Dropdown | `2.0` | Bevel or Round corners. |
| X Offset | Float | `—` | Moves the model along X. |
| Y Offset | Float | `—` | Moves the model along Y. |
| Z Offset | Float | `1.0` | Moves the model along Z, away from the camera. |
| X Rotation | Float | `—` | Rotation around X in degrees. |
| Y Rotation | Float | `—` | Rotation around Y in degrees. |
| Z Rotation | Float | `—` | Rotation around Z in degrees. |
| Lock X/Y | Integer | `1` | Uses one scale value for X and Y. |
| X Scale | Float | `1.0` | Scale of the model. |
| Y Scale | Float | `1.0` | Scale along Y. Shown when Lock X/Y is off. |
| Input | Image | `—` | Image that the result is drawn onto. |
| vGeometry JSON | Text | `—` | Mesh asset (vGeometry) to export, from CreateAsset or MergeAsset. |
| vGeometry | ScriptVal | `—` | Mesh asset (vGeometry) to export, from CreateAsset or MergeAsset. |
| Shape | ScriptVal | `—` | Custom shapes drawn at the dots. Optional. |

</details>

<details>
<summary>Read the full description</summary>

RenderAssetSVG uses the same view controls as RenderAsset: View Mode (Geometry or UV Snapshot), offset, rotation and scale, Field of View (default 90), Screen aspect ratio (16:9), Near 0.1 and Far 1000. Show Lines, Show Dots, Show Index and Show Bounding Box choose the layers.

Instead of an image, the node writes an SVG file to the path in SVG File and sets the SVG text on OutputText. The SVG view box uses the width and height of the Input image. Line, dot and text colors, Line Width (default 0.005) and Dot Radius (default 0.0025) set the look.

The file is written when the node renders, so it needs a render of the frame. Use the file in a vector editor or a plotter. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="export-a-mesh" label="Export a mesh" default>

```
vArrayMergeAsset.Output -> vArrayRenderAssetSVG.vGeometryJSON
Background.Output -> vArrayRenderAssetSVG.Input
```

</TabItem>
<TabItem value="custom-dot-shapes" label="Custom dot shapes">

```
vArrayMergeAsset.Output -> vArrayRenderAssetSVG.vGeometryJSON
vArrayCustom2DShapes.Output -> vArrayRenderAssetSVG.ScriptValShape
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayRenderAsset">vArrayRenderAsset</a>
  <a className="node-chip" href="../Utility/vArrayMergeAsset">vArrayMergeAsset</a>
  <a className="node-chip" href="../Create/vArrayCreateAsset">vArrayCreateAsset</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
