---
sidebar_position: 3
title: vTextSubFormatMultiline
description: "Formats a multi-line template string with input values."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vTextSubFormatMultiline

Formats a multi-line template string with input values.

<div className="node-badge-row">
  <span className="node-badge">Core / Text</span>
  <span className="node-badge">Text</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/text/vTextSubFormatMultiline.png" alt="vTextSubFormatMultiline node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Which | Integer | `—` | Reserved input, referenced by name from inside the node's internal script. |
| Text1 | Text | `—` | The first token value, inserted wherever `&#123;1&#125;` appears in Format. |
| Format | Text | `—` | Multi-line template string containing `&#123;1&#125;`, `&#123;2&#125;`, etc. tokens for each connected input. |
| Display Lines | Integer | `25` | Number of lines shown in the Format text box in the Inspector. |
| Wrap Lines | Integer | `1.0` | Wraps long lines in the Format text box instead of scrolling horizontally. |

<details>
<summary>+1 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| TextN | Text | `—` | Additional input. A new input is added each time the last one is connected. |

</details>

<details>
<summary>Read the full description</summary>

Each input connection on the vTextSubFormat node can be placed exactly where it is needed using a token approach.

A token value is entered using curly braces that surround an integer number like "`\&#123;1\&#125;`" or "`\&#123;2\&#125;`" that represent an input connection number on the node.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vTextMerge">vTextMerge</a>
  <a className="node-chip" href="./vTextSubFormat">vTextSubFormat</a>
  <a className="node-chip" href="./vTextSubJoin">vTextSubJoin</a>
  <a className="node-chip" href="./vTextSubReplace">vTextSubReplace</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
