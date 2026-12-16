---
sidebar_position: 4
title: vTextSubJoin
description: "Dynamically joins strings into one."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vTextSubJoin

Dynamically joins strings into one.

<div className="node-badge-row">
  <span className="node-badge">Core / Text</span>
  <span className="node-badge">Text</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/text/vTextSubJoin.png" alt="vTextSubJoin node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Which | Integer | `—` | Reserved input, referenced by name from inside the node's internal script. |
| Text1 | Text | `—` | First string to join. More Text inputs (Text2, Text3…) are added automatically as each prior one gets wired. |
| Separator | Text | `—` | Character(s) placed between each joined string. |
| TextN | Text | `—` | Additional input. A new input is added each time the last one is connected. |



## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vTextMerge">vTextMerge</a>
  <a className="node-chip" href="./vTextSubFormat">vTextSubFormat</a>
  <a className="node-chip" href="./vTextSubFormatMultiline">vTextSubFormatMultiline</a>
  <a className="node-chip" href="./vTextSubReplace">vTextSubReplace</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
