---
sidebar_position: 3
title: vJSONToFile
description: "Writes a JSON string into a file."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vJSONToFile

Writes a JSON string into a file.

<div className="node-badge-row">
  <span className="node-badge">Core / JSON</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/json/vJSONToFile.png" alt="vJSONToFile node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | Text | `—` | JSON text to write out. |
| File | Text | `—` | Destination path for the saved JSON file. Written when the node is viewed or rendered. |
| Show Input | Integer | `0.0` | Shows or hides the File connection in the Flow view. |

<details>
<summary>Read the full description</summary>

The "File" text field is used to specify the filename of the JSON document to be written to disk.

The JSON file will be saved when the node is viewed/rendered. The contents of the JSON file is sourced from the text based input connection on the node.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vJSONFromFile">vJSONFromFile</a>
  <a className="node-chip" href="./vJSONFromNet">vJSONFromNet</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
