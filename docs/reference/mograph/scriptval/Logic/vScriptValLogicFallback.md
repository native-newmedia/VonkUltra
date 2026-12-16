---
sidebar_position: 9
title: vScriptValLogicFallback
description: "Passes Primary through, or Fallback when Primary is empty."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValLogicFallback

Passes Primary through, or Fallback when Primary is empty.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValLogicFallback.png" alt="vScriptValLogicFallback node" />
</div>

Outputs the Primary array when it has at least one element, otherwise the Fallback array.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Primary | DATATYPE | `—` | Array used when it has at least one element. |
| Fallback | DATATYPE | `—` | Array used when Primary is empty. |

<details>
<summary>Read the full description</summary>

LogicFallback checks whether the Primary array has any elements. If it does, Primary is the output. If it is empty or not connected, the output is the Fallback array.

Only the length is tested. A Primary that holds zeros or a single 0 still counts as present. Both inputs are required sockets.

Use it to keep a graph producing points when an upstream filter such as LogicBetween or LogicDeleteByMask removes everything. The ScriptVal and JSON versions give the same values; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="fallback-grid-when-the-filter-is-empty" label="Fallback grid when the filter is empty" default>

```
vScriptValLogicBetween.Output -> vScriptValLogicFallback.Primary
vScriptValPointsOnGrid.Output -> vScriptValLogicFallback.Fallback
vScriptValLogicFallback.Output -> vScriptValShapeRender.ArrayPoint
```

</TabItem>
<TabItem value="default-list" label="Default list">

```
vScriptValList.Output -> vScriptValLogicFallback.Fallback
vScriptValLogicFallback.Output -> vScriptValLogicCount.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValLogicSelect">vScriptValLogicSelect</a>
  <a className="node-chip" href="./vScriptValLogicBetween">vScriptValLogicBetween</a>
  <a className="node-chip" href="./vScriptValLogicDeleteByMask">vScriptValLogicDeleteByMask</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
