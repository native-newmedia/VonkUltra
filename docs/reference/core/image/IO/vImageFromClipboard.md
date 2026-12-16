---
sidebar_position: 3
title: vImageFromClipboard
description: "Grabs, saves, then loads the current clipboard image."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vImageFromClipboard

Grabs, saves, then loads the current clipboard image.

<div className="node-badge-row">
  <span className="node-badge">Core / Image</span>
  <span className="node-badge">Image</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/image/vImageFromClipboard.png" alt="vImageFromClipboard node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Grab | Float | `—` | Captures the current system clipboard image and loads it as this node's output. Fusion Standalone v9 on Windows only. |

<details>
<summary>Read the full description</summary>

The "Grab" button is used to capture the clipboard contents.

It is a handy way to quickly load an image into the compositing node graph without needing to worry about the filename. This node was designed to work with Fusion Standalone v9 on Windows.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vImageEXRFromFile">vImageEXRFromFile</a>
  <a className="node-chip" href="./vImageEXRToFile">vImageEXRToFile</a>
  <a className="node-chip" href="./vImageFromColor">vImageFromColor</a>
  <a className="node-chip" href="./vImageFromFile">vImageFromFile</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
