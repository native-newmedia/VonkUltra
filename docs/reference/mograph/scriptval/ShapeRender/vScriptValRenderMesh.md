---
sidebar_position: 10
title: vScriptValRenderMesh
description: "Renders sweep mesh data as a shaded 2D image with optional wireframe."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValRenderMesh

Renders sweep mesh data as a shaded 2D image with optional wireframe.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValRenderMesh.png" alt="vScriptValRenderMesh node" />
</div>

Takes the vertices and faces from RenderSweepProfile, rotates and projects them, and draws filled faces and edges onto an image.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| X Offset | Float | `0` | Moves the model along X. |
| Y Offset | Float | `0` | Moves the model along Y. |
| Z Offset | Float | `1.0` | Moves the model along Z, away from the camera. |
| X Rotation | Float | `20` | Rotation around X in degrees. |
| Y Rotation | Float | `30` | Rotation around Y in degrees. |

<details>
<summary>+26 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Z Rotation | Float | `0` | Rotation around Z in degrees. |
| Rotate Around Center | Integer | `1` | Rotates around the model center. |
| Lock X/Y | Integer | `1` | Uses one scale value for X and Y. |
| X Scale | Float | `1.0` | Scale of the model. |
| Y Scale | Float | `1.0` | Scale along Y. Shown when Lock X/Y is off. |
| Field of View | Float | `90.0` | Perspective field of view in degrees. |
| Aspect Ratio | Float | `16 / 9` | Aspect ratio used by the projection. |
| Show Fill | Integer | `1` | Draws the filled surface. |
| Show Wireframe | Integer | `1` | Draws the wireframe. |
| Wire Width | Float | `0.0015` | Width of the wireframe lines. |
| Flat Shading | Integer | `1` | Uses one shade per face. |
| Ambient | Float | `0.15` | Minimum brightness. |
| Light X | Float | `0.6` | Light direction X. |
| Light Y | Float | `0.8` | Light direction Y. |
| Light Z | Float | `-0.5` | Light direction Z. |
| Shade Steps | Integer | `24` | Number of shading levels. |
| Red | Float | `0.1` | Color for the fill. |
| Green | Float | `0.7` | Color for the fill. |
| Blue | Float | `1.0` | Color for the fill. |
| Alpha | Float | `1.0` | Color for the fill. |
| Red | Float | `0.0` | Color for the fill. |
| Green | Float | `1.0` | Color for the fill. |
| Blue | Float | `1.0` | Color for the fill. |
| Alpha | Float | `1.0` | Color for the fill. |
| Background | Image | `—` | Image drawn behind the mesh. |
| Mesh Packet | INPUT_DATATYPE | `—` | Vertices and faces from RenderSweepProfile. |

</details>

<details>
<summary>Read the full description</summary>

RenderMesh reads a mesh packet of vertices and faces. It rotates the mesh with X, Y and Z Rotation (defaults 20, 30 and 0 degrees), scales and moves it, and projects it with Field of View (default 90) and Aspect Ratio (default 16:9). Z Offset defaults to 1.

Show Fill (default on) paints the faces. Flat Shading (default on) lights each face from the Light X, Y and Z direction with an Ambient level of 0.15, quantized into Shade Steps (default 24). Show Wireframe (default on) draws the unique edges with Wire Width (default 0.0015) and its own color.

The image is drawn on the Background input and output as Image. Rotate Around Center (default on) turns the mesh about its own center. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="render-a-swept-tube" label="Render a swept tube" default>

```
vScriptValRenderSweepProfile.Output -> vScriptValRenderMesh.MeshPacket
Background.Output -> vScriptValRenderMesh.Background
vScriptValRenderMesh.Image -> MediaOut1.Input
```

</TabItem>
<TabItem value="preview-a-sweep" label="Preview a sweep">

```
vScriptValRenderMesh.Image -> MediaOut1.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValRenderSweepProfile">vScriptValRenderSweepProfile</a>
  <a className="node-chip" href="./vScriptValRenderPathSweep">vScriptValRenderPathSweep</a>
  <a className="node-chip" href="./vScriptValShapeRender">vScriptValShapeRender</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
