---
sidebar_position: 2
title: vGuideToFile
description: "Writes a vGuide object to a file."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vGuideToFile

Writes a vGuide object to a file.

<div className="node-badge-row">
  <span className="node-badge">Core / Guide</span>
  <span className="node-badge">Guide</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/guide/vGuideToFile.png" alt="vGuideToFile node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| ScriptVal | ScriptVal | `—` | The vGuide object to write out. Typically fed from vGuideCreate, vGuideShape, or vGuideText. |
| File | Text | `—` | Destination path for the saved `.guide` file. Hidden until Show Input is enabled. |
| Show Input | Integer | `0.0` | Reveals the File path control so a destination can be chosen or typed. |



## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vGuideFromFile">vGuideFromFile</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
