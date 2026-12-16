---
sidebar_position: 8
title: vTextNormalizeSlashes
description: "Unifies the slash direction on filepaths."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vTextNormalizeSlashes

Unifies the slash direction on filepaths.

<div className="node-badge-row">
  <span className="node-badge">Core / Text</span>
  <span className="node-badge">Text</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/text/vTextNormalizeSlashes.png" alt="vTextNormalizeSlashes node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Text | Text | `—` | The filepath text to normalize. |
| Slash Direction | Dropdown | `Windows` | Output slash style. Windows (`\\`) or Linux (`/`). |
| Remove Duplicate Slashes | Integer | `0.0` | Collapses adjacent double slashes into one. Avoid this if UNC paths are in use. |

<details>
<summary>Read the full description</summary>

The "Slash Direction" multi-button control allows you to choose if you want Windows (\\) or Linux (/) style slashes for your output text.

The "Remove Duplicate Slashes" checkbox will replace any occurrence for two adjacent slashes with a single slash. This option is something you might not want to use if UNC file paths are common in filenames used in your pipeline.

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
