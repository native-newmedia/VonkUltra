---
sidebar_position: 2
title: vImageSlashCommand
description: "Run a Console Fuse SlashCommand as a node."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vImageSlashCommand

Run a Console Fuse SlashCommand as a node.

<div className="node-badge-row">
  <span className="node-badge">Core / Image</span>
  <span className="node-badge">Image</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/image/vImageSlashCommand.png" alt="vImageSlashCommand node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | Image | `—` | Image passed through unchanged. |
| Text | Text | `—` | The Console Fuse SlashCommand to run, e.g. `/footage list`. See the examples row below. |
| Display Lines | Integer | `25` | Number of visible lines in the Text editor before scrolling. |
| Wrap Lines | Integer | `0.0` | Wraps long lines in the Text editor instead of scrolling horizontally. |
| Show Input | Integer | `0.0` | Reveals the wire for the Text connection in the Flow view. |

<details>
<summary>+1 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| N | Float | `—` | Read-only list of example SlashCommands. |

</details>



## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vImageProcessOpen">vImageProcessOpen</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
