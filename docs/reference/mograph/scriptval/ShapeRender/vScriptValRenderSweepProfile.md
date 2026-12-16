---
sidebar_position: 15
title: vScriptValRenderSweepProfile
description: "Sweeps a 2D profile along a path and outputs ribbon or tube mesh data."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValRenderSweepProfile

Sweeps a 2D profile along a path and outputs ribbon or tube mesh data.

<div className="node-badge-row">
  <span className="node-badge node-badge--advanced">Advanced</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValRenderSweepProfile.png" alt="vScriptValRenderSweepProfile node" />
</div>

Builds vertices and triangle faces by placing the Profile at every path point. Width scales the profile along the path.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Close Profile | Integer | `1` | Connects the last profile point to the first. |
| Closed Path | Integer | `0` | Connects the last path point to the first. |
| Caps | Integer | `1` | Closes the ends of the swept mesh. |
| Default Width | Float | `1` | Width used when no Width input is connected. |
| Path/Packet | DATATYPE | `—` | Path to sweep along. Points, or a packet with tangent, normal, binormal, width and a closed flag. |

<details>
<summary>+2 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Profile | DATATYPE | `—` | 2D points of the profile that is swept along the path. |
| Width | DATATYPE | `—` | Optional width per path point. Missing values repeat the last value; Default Width is used when empty. |

</details>

<details>
<summary>Read the full description</summary>

RenderSweepProfile reads a path and a profile. At each path point the profile is placed in a frame built from the path (tangent, normal, binormal) and scaled by the width at that point. Neighboring rings are joined by faces.

Close Profile (default on) joins the last profile point to the first. Closed Path (default off) joins the end of the path to its start, and is also on when the path packet says it is closed. Caps (default on) fills the two ends with fans around the first and last path point. Default Width (default 1) is used when no widths are given.

With fewer than 2 path points or 2 profile points, the vertex and face lists are empty. The output is mesh data that holds the vertices, faces and counts, not an image. The ScriptVal and JSON versions give the same image; only the data socket type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="sweep-a-profile-along-a-path" label="Sweep a profile along a path" default>

```
vScriptValFromSpline.Output -> vScriptValRenderSweepProfile.PathPacket
vScriptValPointsOnCircle.Output -> vScriptValRenderSweepProfile.Profile
```

</TabItem>
<TabItem value="pass-the-mesh-on" label="Pass the mesh on">

```
vScriptValRenderSweepProfile.Output -> vScriptValRenderMesh.MeshPacket
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValRenderPathSweep">vScriptValRenderPathSweep</a>
  <a className="node-chip" href="./vScriptValRenderMesh">vScriptValRenderMesh</a>
  <a className="node-chip" href="../Create/vScriptValFromSpline">vScriptValFromSpline</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
