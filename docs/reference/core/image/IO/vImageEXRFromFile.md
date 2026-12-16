---
sidebar_position: 1
title: vImageEXRFromFile
description: "Reads an EXR image from a file."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vImageEXRFromFile

Reads an EXR image from a file.

<div className="node-badge-row">
  <span className="node-badge">Core / Image</span>
  <span className="node-badge">Image</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/image/vImageEXRFromFile.png" alt="vImageEXRFromFile node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Filename | Text | `—` | Path to the EXR file to load. Can be driven externally by a Text data type connection. |
| EXR Part Number | Integer | `1` | EXR part number to read. Default 1. |
| Time Mode | Dropdown | `Static Frame` | How the frame to read is chosen: Static Frame, Current Frame (the comp time), Request Time (the render time) or Time (the Time control). |
| Time | Integer | `0.0` | Frame used when Time Mode is Time. Default 0. |
| Show Input | Integer | `1.0` | Shows or hides the Filename and Time connections in the Flow view. |

<details>
<summary>Read the full description</summary>

The "Filename" control is used to define the image filename to load.

It can be driven externally by a Text data type connection to the node. The "EXR Part Number" control allows you to select another part element from a multi-part image document. This control can be a bit temperamental so make sure to save the comp document first before changing this value to avoid any loss of time and productivity. The "Time Mode" control allows you to adjust how the frame number for image sequences is processed.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vImageEXRToFile">vImageEXRToFile</a>
  <a className="node-chip" href="./vImageFromClipboard">vImageFromClipboard</a>
  <a className="node-chip" href="./vImageFromColor">vImageFromColor</a>
  <a className="node-chip" href="./vImageFromFile">vImageFromFile</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
