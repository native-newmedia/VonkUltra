---
sidebar_position: 1
title: vNumberDoString
description: "Return a Number object from running a string of Lua code."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vNumberDoString

Return a Number object from running a string of Lua code.

<div className="node-badge-row">
  <span className="node-badge">Core / Number</span>
  <span className="node-badge">Number</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/number/vNumberDoString.png" alt="vNumberDoString node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Which | Integer | `—` | Reserved input, referenced by name from inside the Lua Script. |
| Number1 | Float | `—` | Reserved input, referenced by name from inside the Lua Script. |
| Script Header Wire | Text | `—` | Optional Text input wired in as a header/preamble string, available to the script. |
| > | Float | `—` | Run button. Executes the Lua Script and returns its result as this node's output. |
| Script | Text | `—` | The Lua code to execute. Its return value becomes the node's Number output. |

<details>
<summary>+6 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Display Lines | Integer | `25` | Number of lines shown in the code text box before it scrolls. Default 25, minimum 1. |
| Wrap Lines | Integer | `0.0` | Wraps long lines in the code text box instead of scrolling sideways. |
| Show Input | Integer | `1.0` | Shows or hides the Script connection in the Flow view. |
| Show Code | Integer | `0.0` | Prints the generated Lua script to the Console on every render. |
| Show Dump | Integer | `0.0` | Prints the returned table to the Console on every render. |
| NumberN | Float | `—` | Additional input. A new input is added each time the last one is connected. |

</details>



## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vNumberProcessOpen">vNumberProcessOpen</a>
  <a className="node-chip" href="./vNumberSlashCommand">vNumberSlashCommand</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
