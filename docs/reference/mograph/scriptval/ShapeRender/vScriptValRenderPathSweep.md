---
sidebar_position: 11
title: vScriptValRenderPathSweep
description: "Previews a profile swept along a path as an image and outputs the mesh data."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValRenderPathSweep

Previews a profile swept along a path as an image and outputs the mesh data.

<div className="node-badge-row">
  <span className="node-badge node-badge--advanced">Advanced</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValRenderPathSweep.png" alt="vScriptValRenderPathSweep node" />
</div>

Builds swept geometry from a path packet and a profile, draws it with fill, wireframe, center path and points, and outputs the geometry.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Preview Mode | Dropdown | `Adaptive` | Adaptive, Ribbon, Tube, or Wireframe Only. |
| X Offset | Float | `0` | Moves the model along X. |
| Y Offset | Float | `0` | Moves the model along Y. |
| Z Offset | Float | `1.0` | Moves the model along Z, away from the camera. |
| X Rotation | Float | `20` | Rotation around X in degrees. |

<details>
<summary>+36 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Y Rotation | Float | `30` | Rotation around Y in degrees. |
| Z Rotation | Float | `0` | Rotation around Z in degrees. |
| Rotate Around Center | Integer | `1` | Rotates around the model center. |
| Lock X/Y | Integer | `1` | Uses one scale value for X and Y. |
| X Scale | Float | `1.0` | Scale of the model. |
| Y Scale | Float | `1.0` | Scale along Y. Shown when Lock X/Y is off. |
| Field of View | Float | `90.0` | Perspective field of view in degrees. |
| Aspect Ratio | Float | `16 / 9` | Aspect ratio used by the projection. |
| Profile Preset | Dropdown | `Auto / External` | Auto / External, Ribbon, Square, or Circle. |
| Preset Sides | Integer | `8` | Sides of the profile preset. |
| Close Profile | Integer | `1` | Connects the last profile point to the first. |
| Closed Path | Integer | `0` | Connects the last path point to the first. |
| Default Width | Float | `1` | Width used when no Width input is connected. |
| Show Fill | Integer | `1` | Draws the filled surface. |
| Show Wireframe | Integer | `1` | Draws the wireframe. |
| Show Center Path | Integer | `1` | Draws the center path. |
| Show Path Points | Integer | `0` | Draws the path points. |
| Wire Width | Float | `0.0015` | Width of the wireframe lines. |
| Path Width | Float | `0.001` | Width of the center path line. |
| Point Radius | Float | `0.004` | Radius of the path points. |
| Red | Float | `0.10` | Color for the fill. |
| Green | Float | `0.7` | Color for the fill. |
| Blue | Float | `1.0` | Color for the fill. |
| Alpha | Float | `0.15` | Color for the fill. |
| Red | Float | `0.0` | Color for the fill. |
| Green | Float | `1.0` | Color for the fill. |
| Blue | Float | `1.0` | Color for the fill. |
| Alpha | Float | `1.0` | Color for the fill. |
| Red | Float | `1.0` | Color for the fill. |
| Green | Float | `0.6` | Color for the fill. |
| Blue | Float | `0.0` | Color for the fill. |
| Alpha | Float | `1.0` | Color for the fill. |
| Background | Image | `—` | Image drawn behind the preview. |
| Geometry / Path Packet | INPUT_DATATYPE | `—` | Path to sweep along: points, or a packet with frame data. |
| Profile | INPUT_DATATYPE | `—` | 2D profile points. Used when Profile Preset is Auto / External. |
| Width | INPUT_DATATYPE | `—` | Optional width per path point. |

</details>

<details>
<summary>Read the full description</summary>

RenderPathSweep combines the sweep of RenderSweepProfile with a preview. Preview Mode is Adaptive (default), Ribbon, Tube or Wireframe Only. Profile Preset is Auto / External (default, uses the Profile input), Ribbon, Square or Circle, with Preset Sides (default 8).

Close Profile (default on), Closed Path (default off) and Default Width (default 1) work as in RenderSweepProfile. The preview uses its own camera: rotation (defaults 20, 30, 0), offset (Z default 1), scale, Field of View (default 90) and Aspect Ratio.

Show Fill, Show Wireframe and Show Center Path are on by default, Show Path Points is off. The image is drawn on the Background input and output as Image. Geometry outputs the mesh data. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="preview-a-swept-tube" label="Preview a swept tube" default>

```
vScriptValFromSpline.Output -> vScriptValRenderPathSweep.Data
vScriptValRenderPathSweep.Image -> MediaOut1.Input
```

</TabItem>
<TabItem value="custom-profile" label="Custom profile">

```
vScriptValPointsOnCircle.Output -> vScriptValRenderPathSweep.Profile
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValRenderSweepProfile">vScriptValRenderSweepProfile</a>
  <a className="node-chip" href="./vScriptValRenderMesh">vScriptValRenderMesh</a>
  <a className="node-chip" href="../Create/vScriptValFromSpline">vScriptValFromSpline</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
