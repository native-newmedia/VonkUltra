---
sidebar_position: 1
title: vImageHook
description: "Passes an image through unchanged so that a node outside the main flow gets evaluated."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vImageHook

Passes an image through unchanged so that a node outside the main flow gets evaluated.

<div className="node-badge-row">
  <span className="node-badge">Core / Image</span>
  <span className="node-badge">Image</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/image/vImageHook.png" alt="vImageHook node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | DATATYPE | `—` | Image passed through unchanged. Connect this into the comp so the hook is evaluated. |
| Pattern | Text | `—` | Regular expression text stored on the node. Process() does not read it. |
| Priority | Integer | `0` | Number stored on the node. Process() does not read it. |
| Loader | Image | `—` | Optional connection to a Loader node. Process() does not read it. |
| Show Loader | Integer | `0.0` | Reveals the wire for the Loader connection in the Flow view. |

<details>
<summary>+7 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Node Graph | Text | `—` | Text stored on the node. Process() does not read it. |
| Always Apply | Integer | `0.0` | Checkbox stored on the node. Process() does not read it. |
| Show Input | Integer | `1.0` | Reveals the wire for the Input connection in the Flow view. |
| Get Color | Float | `—` | Copies the connected node's tile and text colour onto this node. |
| Get Name | Float | `—` | Renames this node to match its connected source node, for easy identification. |
| Get Source | Float | `—` | Selects and activates the connected source node in the flow. A quick way to jump to it. |
| Process | Integer | `1.0` | Enables this hook. Turn off to temporarily disable it without disconnecting it. |

</details>

<details>
<summary>Read the full description</summary>

The vImageHook node in the Vonk Ultra Core Image toolkit.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vImageRouter">vImageRouter</a>
  <a className="node-chip" href="./vImageSwitch">vImageSwitch</a>
  <a className="node-chip" href="./vImageWireless">vImageWireless</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
