---
sidebar_position: 1
title: vScriptValFromEXRFile
description: "Convert OpenEXR header, part, and channel data into a ScriptVal."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValFromEXRFile

Convert OpenEXR header, part, and channel data into a ScriptVal.

<div className="node-badge-row">
  <span className="node-badge">Core / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/scriptval/vScriptValFromEXRFile.png" alt="vScriptValFromEXRFile node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| EXR File | Text | `—` | Path to the EXR file to inspect. Only the header/part/channel structure is read. Pixel data is never loaded. |
| Show Input | Integer | `1.0` | Reveals the wire for the EXR File connection in the Flow view. |

<details>
<summary>Read the full description</summary>

This node is useful for generating a listing of the channel and part data from an EXR image without having to load the pixel data into a frame buffer. Sample output from the "vScriptValFromEXRFile" node when formatted as text based Lua table output looks like: \&#123; Source = "/Volumes/Farm/Houdini Karma.exr", Filename = "Houdini Karma.exr" Ext = ".exr", Type = "EXRPart", Parts = \&#123; \&#123; Name = "C", Width = 3840, Height = 1600, PixelAspectRatio = 1, CenterX = 0, CenterY = 0, Channels = \&#123; \&#123; XSampling = 1, YSampling = 1, PLinear = false, Name = "A", Type = 1 \&#125;, \&#123; XSampling = 1, YSampling = 1, PLinear = false, Name = "B", Type = 1 \&#125;, \&#123; XSampling = 1, YSampling = 1, PLinear = false, Name = "G", Type = 1 \&#125;, \&#123; XSampling = 1, YSampling = 1, PLinear = false, Name = "R", Type = 1 \&#125; \&#125; \&#125;, \&#125;, \&#125;

</details>



{/*
Rendered from content-pipeline record (reviewed).
*/}
