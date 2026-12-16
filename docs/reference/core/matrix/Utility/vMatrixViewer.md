---
sidebar_position: 4
title: vMatrixViewer
description: "View vMatrix content in the Inspector."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vMatrixViewer

View vMatrix content in the Inspector.

<div className="node-badge-row">
  <span className="node-badge">Core / Matrix</span>
  <span className="node-badge">Matrix</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/matrix/vMatrixViewer.png" alt="vMatrixViewer node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Transpose Matrix | Integer | `0.0` | Swaps rows and columns before displaying the decomposed translation/rotation/scale values. |
| Show Dump | Integer | `0.0` | Prints the matrix and its decomposed values to the console each frame. |
| Matrix1 | Text | `—` | Matrix to display, as matrix text. An empty input shows the identity matrix. |
| Transform | ScriptVal | `—` | Translation, rotation and scale read from the matrix. |

<details>
<summary>Read the full description</summary>

This allows you to see the XYZ translation, rotation, and scale values for a vMatrix.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vMatrixConcatenateHorizontal">vMatrixConcatenateHorizontal</a>
  <a className="node-chip" href="./vMatrixConcatenateVertical">vMatrixConcatenateVertical</a>
  <a className="node-chip" href="./vMatrixSlice">vMatrixSlice</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
