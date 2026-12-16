---
sidebar_position: 1
title: vBase64EncodeFromFile
description: "Base64 encodes a file into a Fusion Text object."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vBase64EncodeFromFile

Base64 encodes a file into a Fusion Text object.

<div className="node-badge-row">
  <span className="node-badge">Core / Base64</span>
  <span className="node-badge">Base64</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/base64/vBase64EncodeFromFile.png" alt="vBase64EncodeFromFile node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| File | Text | `—` | Path to the file to Base64-encode. |
| Show Input | Integer | `0.0` | Shows or hides the File connection in the Flow view. |

<details>
<summary>Read the full description</summary>

This node converts the contents of an external file into a Base64 format. This can help with tasks like creating PNG format imagery that can be embedded inside a Fuse GUI as a block of base64 encoded data. The "File" input field is used to specify the filepath to a document.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vBase64EncodeFromText">vBase64EncodeFromText</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
