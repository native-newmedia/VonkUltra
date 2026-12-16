---
sidebar_position: 5
title: vImageFromFile
description: "Reads an Image object from a file."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vImageFromFile

Reads an Image object from a file.

<div className="node-badge-row">
  <span className="node-badge">Core / Image</span>
  <span className="node-badge">Image</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/image/vImageFromFile.png" alt="vImageFromFile node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | Text | `—` | Path to the image (or image sequence) to load. Can be driven externally by a Text data type connection. |
| Time Mode | Dropdown | `Static Frame` | How the frame number of an image sequence is chosen. Static Frame uses the number parsed from the file name (0 if there is none). Current Frame follows the comp playhead. Request Time follows the time of the render request. Time uses the frame number set in the Time control. |
| Time | Integer | `0.0` | Frame number to load. Used only when Time Mode is Time. |
| Show Input | Integer | `0.0` | Shows or hides the Input and Time connections in the Flow view. |

<details>
<summary>Read the full description</summary>

The "Input" control is used to define the image filename to load.

It can be driven externally by a Text data type connection to the node. The "Time Mode" control allows you to adjust how the frame number for image sequences is processed.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vImageEXRFromFile">vImageEXRFromFile</a>
  <a className="node-chip" href="./vImageEXRToFile">vImageEXRToFile</a>
  <a className="node-chip" href="./vImageFromClipboard">vImageFromClipboard</a>
  <a className="node-chip" href="./vImageFromColor">vImageFromColor</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
