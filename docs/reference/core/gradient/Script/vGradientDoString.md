---
sidebar_position: 1
title: vGradientDoString
description: "Return a Gradient object from running a string of Lua code."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vGradientDoString

Return a Gradient object from running a string of Lua code.

<div className="node-badge-row">
  <span className="node-badge">Core / Gradient</span>
  <span className="node-badge">Gradient</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/gradient/vGradientDoString.png" alt="vGradientDoString node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Gradient | DATATYPE | `—` | Optional Gradient value passed into the Lua script's environment. |
| Script Header Wire | Text | `—` | Optional wired-in Lua source prepended to the script before it runs. Useful for sharing common helper functions across multiple vGradientDoString nodes. |
| > | Float | `—` | Selects and activates the node connected to Script Header Wire. A quick way to jump to it. |
| Input | Text | `—` | Lua code to execute. It must `return` a Gradient-formatted table, e.g. `return &#123; &#123;P=0,R=1,G=0,B=0,A=1&#125;, &#123;P=1,R=0,G=0,B=1,A=1&#125; &#125;`. |
| Display Lines | Integer | `25` | Number of lines shown in the code text box before it scrolls. Default 25, minimum 1. |

<details>
<summary>+4 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Wrap Lines | Integer | `0.0` | Wraps long lines in the code text box instead of scrolling sideways. |
| Show Input | Integer | `1.0` | Shows or hides the Input connection in the Flow view. |
| Show Code | Integer | `0.0` | Prints the generated Lua script to the Console on every render. |
| Show Dump | Integer | `0.0` | Prints the returned table to the Console on every render. |

</details>

<details>
<summary>Read the full description</summary>

The code you run is expected to return a Gradient formatted Lua table structure: return \&#123;\&#125; or return tbl or return \&#123; \&#123; P = 0, R = 1, G = 0, B = 0, A = 1.0 \&#125;, \&#123; P = 0.5, R = 0, G = 1, B = 0, A = 1.0 \&#125;, \&#123; P = 1, R = 0, G = 0, B = 1, A = 1.0 \&#125; \&#125;

</details>



{/*
Rendered from content-pipeline record (reviewed).
*/}
