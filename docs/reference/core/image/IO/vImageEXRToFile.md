---
sidebar_position: 2
title: vImageEXRToFile
description: "Saves an EXR image to disk."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vImageEXRToFile

Saves an EXR image to disk.

<div className="node-badge-row">
  <span className="node-badge">Core / Image</span>
  <span className="node-badge">Image</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/image/vImageEXRToFile.png" alt="vImageEXRToFile node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | Image | `—` | Image to save as EXR. |
| Filename | Text | `—` | Destination path for the saved file. Can be driven externally by a Text data type connection. |
| Compression | Dropdown | `ZIP Scanline` | EXR compression: None, RLE, ZIP Scanline, ZIP, Piz (wavelet), Pxr24, B44, B44A, DWA or DWAB. Default ZIP Scanline. |

<details>
<summary>Read the full description</summary>

The "Filename" control can be driven externally by a Text data type connection to the node.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vImageEXRFromFile">vImageEXRFromFile</a>
  <a className="node-chip" href="./vImageFromClipboard">vImageFromClipboard</a>
  <a className="node-chip" href="./vImageFromColor">vImageFromColor</a>
  <a className="node-chip" href="./vImageFromFile">vImageFromFile</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
