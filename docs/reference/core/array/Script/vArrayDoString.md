---
sidebar_position: 1
title: vArrayDoString
description: "Return Array text from running a string of Lua code."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayDoString

Return Array text from running a string of Lua code.

<div className="node-badge-row">
  <span className="node-badge">Core / Array</span>
  <span className="node-badge">Array</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/array/vArrayDoString.png" alt="vArrayDoString node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | Text | `—` | Optional JSON array text passed into the Lua script's environment. |
| Script Header Wire | Text | `—` | Optional wired-in Lua source prepended to Script before it runs. Useful for sharing common helper functions across multiple vArrayDoString nodes. |
| > | Float | `—` | Run button. Executes the Lua script. |
| Script | Text | `—` | Lua code to execute. Its return value becomes the node's JSON array text output. |
| Display Lines | Integer | `25` | Number of lines shown in the code text box before it scrolls. Default 25, minimum 1. |

<details>
<summary>+5 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Wrap Lines | Integer | `0.0` | Wraps long lines in the code text box instead of scrolling sideways. |
| Show Input | Integer | `1.0` | Shows or hides the Script connection in the Flow view. |
| Show Code | Integer | `0.0` | Prints the generated Lua script to the Console on every render. |
| Show Dump | Integer | `0.0` | Prints the returned table to the Console on every render. |
| Sort List | Integer | `0.0` | Sorts the decoded input table and the returned table with table.sort. Affects array-style lists only. Object keys keep their order. |

</details>




{/*
Rendered from content-pipeline record (reviewed).
*/}
