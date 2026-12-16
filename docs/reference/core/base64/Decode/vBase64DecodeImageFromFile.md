---
sidebar_position: 2
title: vBase64DecodeImageFromFile
description: "Base64 decodes an image from a file."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vBase64DecodeImageFromFile

Base64 decodes an image from a file.

<div className="node-badge-row">
  <span className="node-badge">Core / Base64</span>
  <span className="node-badge">Base64</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/base64/vBase64DecodeImageFromFile.png" alt="vBase64DecodeImageFromFile node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | Text | `—` | Path to a file containing Base64-encoded image data to decode. |
| Show Input | Integer | `0.0` | Shows or hides the Input connection in the Flow view. |

<details>
<summary>Read the full description</summary>

A Base64 encoded image is extracted from an external file, and converted into an image data type that can be displayed in the Fusion viewer window context. The "Input" field is used to specify the filepath to an image that is currently Base64 encoded.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vBase64DecodeFromText">vBase64DecodeFromText</a>
  <a className="node-chip" href="./vBase64DecodeImageFromText">vBase64DecodeImageFromText</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
