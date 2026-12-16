---
sidebar_position: 3
title: vTextTernary
description: "Compare a value and return one of two possible strings as the result."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vTextTernary

Compare a value and return one of two possible strings as the result.

<div className="node-badge-row">
  <span className="node-badge">Core / Text</span>
  <span className="node-badge">Text</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/text/vTextTernary.png" alt="vTextTernary node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Term 1 | Float | `0` | Condition. It counts as true when it is 1 or greater. Values below 1, including 0, count as false. |
| True | Text | `—` | String output when Term 1 is true. |
| False | Text | `—` | String output when Term 1 is false. |
| Display Lines | Integer | `5` | Number of lines shown in the True/False text boxes in the Inspector. |
| Wrap Lines | Integer | `1.0` | Wraps long lines in the True/False text boxes instead of scrolling horizontally. |

<details>
<summary>+1 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Show Input | Integer | `0.0` | Reveals the wire for the Term 1 connection in the Flow view. |

</details>



## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vTextEqual">vTextEqual</a>
  <a className="node-chip" href="./vTextNotEqual">vTextNotEqual</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
