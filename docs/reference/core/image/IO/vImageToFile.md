---
sidebar_position: 8
title: vImageToFile
description: "Saves a jpg/exr/png/bmp/raw/fusepic image sequence to disk."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vImageToFile

Saves a jpg/exr/png/bmp/raw/fusepic image sequence to disk.

<div className="node-badge-row">
  <span className="node-badge">Core / Image</span>
  <span className="node-badge">Image</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/image/vImageToFile.png" alt="vImageToFile node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| File | Text | `—` | Destination path for the saved image sequence (jpg/exr/png/bmp/raw/fusepic). Can be driven externally by a Text data type connection. |
| Show Input | Integer | `0.0` | Shows or hides the File connection in the Flow view. |
| Input | Image | `—` | Image that the result is drawn onto. |

<details>
<summary>Read the full description</summary>

The "File" control can be driven externally by a Text data type connection to the node.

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
