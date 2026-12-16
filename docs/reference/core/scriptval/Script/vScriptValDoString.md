---
sidebar_position: 2
title: vScriptValDoString
description: "Return a ScriptVal object from running a string of Lua code."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValDoString

Return a ScriptVal object from running a string of Lua code.

<div className="node-badge-row">
  <span className="node-badge">Core / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/scriptval/vScriptValDoString.png" alt="vScriptValDoString node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| ScriptVal | DATATYPE | `—` | Optional ScriptVal input, accessible in the script as the Lua table variable `tbl`. Use vScriptValMerge first to combine several ScriptVal objects into one before wiring it here. |
| Script Header Wire | Text | `—` | Optional wired-in Lua source prepended to the script before it runs. Typically sourced from a vTextCreateMultiline or vTextFromFile node, for shared helper functions. |
| > | Float | `—` | Selects and activates the node connected to Script Header Wire. A quick way to jump to it. |
| Input | Text | `—` | Lua code to execute, e.g. `for i, v in ipairs(tbl) do end`. Its `return` value becomes the node's ScriptVal output. |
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

The ScriptVal based input connection on the node can be accessed in the script using a Lua table variable named "tbl".

The ScriptVal based output connection on the node receives the data that is defined by the "return" command. The "Script Header Wire" input is used to specify a text datatype connection of code that is appended to the top of the Lua Script field contents when run. The script content connected to the Script Header Wire field is typically sourced from a vTextCreateMultiline or vTextFromFile node. The vScriptValMerge node can be used to combine multiple ScriptVal objects before they are passed into the vScriptValDoString node. In your Lua Script code you can iterate through each record in the Lua table data using: for i, v in ipairs(tbl) do end If you need to temporarily troubleshoot the internals of what your code is doing in the vScriptValDoString node there are two diagnostic checkbox controls labelled "Show Code" and "Show Dump". The output from those options is displayed in the Console window. For performance reasons you probably want to leave those options turned off most of the time when rendering long sequences in Fusion to reduce the Console logging overhead.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValDoFile">vScriptValDoFile</a>
  <a className="node-chip" href="./vScriptValDoStringMultiplex">vScriptValDoStringMultiplex</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
