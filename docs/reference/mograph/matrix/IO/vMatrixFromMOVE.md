---
sidebar_position: 1
title: vMatrixFromMOVE
description: "Reads a matrix per frame from Maya MOVE ASCII text."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vMatrixFromMOVE

Reads a matrix per frame from Maya MOVE ASCII text.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / Matrix</span>
  <span className="node-badge">Matrix</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/matrix/vMatrixFromMOVE.png" alt="vMatrixFromMOVE node" />
</div>

Reads one line of a MOVE file per frame, or the line chosen with Index, and turns its translate, rotate and scale values into a matrix.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input Source | Dropdown | `File` | Where the MOVE text comes from: File (default), URL or Text. |
| Filename | Text | `—` | Path of the MOVE file, used with File. |
| URL | Text | `—` | Address of the MOVE text, used with URL. |
| Input | Text | `—` | Data to process. |
| Channel 1 | Dropdown | `Translate` | What the first group of three numbers is: Translate (default), Rotate or Scale. |

<details>
<summary>+8 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Channel 2 | Dropdown | `Rotate` | What the second group is: None, Translate, Rotate or Scale. Default Rotate. |
| Channel 3 | Dropdown | `Scale` | What the third group is: None, Translate, Rotate or Scale. Default Scale. |
| Rotation Order | Dropdown | ` XYZ ` | Order in which the rotations are combined: XYZ (default), XZY, YXZ, YZX, ZXY or ZYX. |
| Scale File Units By | Float | `1` | Multiplier for the values from the file. Default 1. |
| Timing Mode | Dropdown | `Timecode` | Timecode (default) uses the frame as line number, Index uses the Index control. |
| Sequence Offset | Integer | `0` | Added to the frame in Timecode mode. Default 0. |
| Index | Integer | `1` | Line used in Index mode. Minimum 1, default 1. |
| Show Timing Inputs | Integer | `1.0` | Shows or hides the timing controls. Default on. |

</details>

<details>
<summary>Read the full description</summary>

MatrixFromMOVE reads text from a file, a URL or the Input socket, chosen with Input Source (File, URL or Text). Each line holds groups of three numbers. Channel 1, Channel 2 and Channel 3 say what each group means: Translate, Rotate or Scale. Defaults are Translate, Rotate and Scale.

Timing Mode Timecode uses the current frame plus Sequence Offset as the line number, counting from 0. Index uses the Index control (default 1) as the line number, counting from 0. Scale File Units By (default 1) multiplies the file values and Rotation Order sets how the rotations combine.

The output is the matrix as text. If no line matches, the output is whatever the last match produced.

</details>

## Example Connections

<Tabs>
<TabItem value="read-a-camera-move" label="Read a camera move" default>

```
vMatrixFromMOVE.Output -> vMatrixToMOVE.Matrix1
```

</TabItem>
<TabItem value="convert-a-move" label="Convert a move">

```
vMatrixFromMOVE.Output -> vMatrixToMOVE.Matrix1
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vMatrixToMOVE">vMatrixToMOVE</a>
  <a className="node-chip" href="../Create/vMatrixCreateTRS">vMatrixCreateTRS</a>
  <a className="node-chip" href="../../array/Utility/vArrayMergeOBJ">vArrayMergeOBJ</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
