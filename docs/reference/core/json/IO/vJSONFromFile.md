---
sidebar_position: 1
title: vJSONFromFile
description: "Reads a JSON string from a file."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vJSONFromFile

Reads a JSON string from a file.

<div className="node-badge-row">
  <span className="node-badge">Core / JSON</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/json/vJSONFromFile.png" alt="vJSONFromFile node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | Text | `—` | Path to the JSON file to read. Loaded when the node is viewed or rendered. |
| Show Input | Integer | `0.0` | Shows or hides the Input connection in the Flow view. |

<details>
<summary>Read the full description</summary>

The "Input" text field is used to specify the disk-based filename of the JSON document to be read.

The JSON file will be loaded when the node is viewed/rendered. The contents of the JSON file is returned via a text based data type output connection on the node.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vJSONFromNet">vJSONFromNet</a>
  <a className="node-chip" href="./vJSONToFile">vJSONToFile</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
