---
sidebar_position: 9
title: vTextParseFilename
description: "Creates a Fusion Text object by parsing a filepath."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vTextParseFilename

Creates a Fusion Text object by parsing a filepath.

<div className="node-badge-row">
  <span className="node-badge">Core / Text</span>
  <span className="node-badge">Text</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/text/vTextParseFilename.png" alt="vTextParseFilename node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Text | Text | `—` | The filepath (absolute, relative, or PathMap-based) to parse. |
| Parse | Dropdown | `FullPath` | Which part of the filepath to return. FullPath, FullPathMap, Path, PathMap, FullName, Name, CleanName, SNum, Number, Extension, Padding, UNC, or Path + Name. |
| Show Input | Integer | `1.0` | Shows or hides the Text connection in the Flow view. |

<details>
<summary>Read the full description</summary>

The "Text" input field supports a filepath style of string that contains absolute or relative filepaths (including the use of Fusion PathMaps).

The "Parse" ComboControl entries include: "FullPath", "FullPathMap", "Path", "PathMap", "FullName", "Name", "CleanName", "SNum", "Number", "Extension", "Padding", "UNC", and "Path + Name".

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vTextDelay">vTextDelay</a>
  <a className="node-chip" href="./vTextDump">vTextDump</a>
  <a className="node-chip" href="./vTextExpandEscapedCharacters">vTextExpandEscapedCharacters</a>
  <a className="node-chip" href="./vTextFromCSVViewer">vTextFromCSVViewer</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
