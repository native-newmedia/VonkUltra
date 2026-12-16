---
sidebar_position: 2
title: vMatrixToMOVE
description: "Writes matrices over a frame range as Maya MOVE ASCII text."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vMatrixToMOVE

Writes matrices over a frame range as Maya MOVE ASCII text.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / Matrix</span>
  <span className="node-badge">Matrix</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/matrix/vMatrixToMOVE.png" alt="vMatrixToMOVE node" />
</div>

Samples Matrix1 at each frame from Start Frame to End Frame and writes one text line of translate, rotate and scale values per frame.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Export Translation | Integer | `1.0` | Writes the translation values. Default on. |
| Export Rotation  | Integer | `1.0` | Writes the rotation values. Default on. |
| Export Scale  | Integer | `0.0` | Writes the scale values. Default off. |
| Start Frame | Integer | `0` | First frame sampled. Minimum 0, default 0. |
| End Frame | Integer | `0` | Last frame sampled. Minimum 0, default 0. |

<details>
<summary>+4 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Step | Float | `1` | Frame step. Minimum 1, default 1. |
| Transpose Matrix | Integer | `0.0` | Transposes each matrix before reading it. Default off. |
| Show Input | Integer | `0.0` | Shows or hides the range controls. Default off. |
| Matrix1 | Text | `—` | Matrix sampled at each frame. |

</details>

<details>
<summary>Read the full description</summary>

MatrixToMOVE reads the matrix at each frame in the range, Start Frame to End Frame in steps of Step (defaults 0, 0 and 1). From each matrix it reads translation from the last row, rotation angles in degrees and scale from the row lengths.

Export Translation (default on), Export Rotation (default on) and Export Scale (default off) choose which groups of three numbers are written, with four decimals. Transpose Matrix swaps rows and columns first, for matrices stored the other way.

The output is text that can be saved to a file or fed to MatrixFromMOVE. Show Input shows the range controls.

</details>

## Example Connections

<Tabs>
<TabItem value="export-a-built-matrix" label="Export a built matrix" default>

```
vMatrixCreateTRS.Output -> vMatrixToMOVE.Matrix1
```

</TabItem>
<TabItem value="round-trip" label="Round trip">

```
vMatrixFromMOVE.Output -> vMatrixToMOVE.Matrix1
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vMatrixFromMOVE">vMatrixFromMOVE</a>
  <a className="node-chip" href="../Create/vMatrixCreateTRS">vMatrixCreateTRS</a>
  <a className="node-chip" href="../../array/Temporal/vArrayAccumulatorXform">vArrayAccumulatorXform</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
