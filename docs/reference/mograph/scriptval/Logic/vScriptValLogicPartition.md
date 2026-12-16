---
sidebar_position: 13
title: vScriptValLogicPartition
description: "Splits an array into the elements where a mask is set and the rest."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValLogicPartition

Splits an array into the elements where a mask is set and the rest.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValLogicPartition.png" alt="vScriptValLogicPartition node" />
</div>

Sends each Input element to Pass when the Mask at the same index is above 0, otherwise to Fail.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | DATATYPE | `—` | Array to split. |
| Mask | DATATYPE | `—` | Mask array. A value above 0 sends the element to Pass. |

<details>
<summary>Read the full description</summary>

LogicPartition reads Input and Mask by index. Elements with a mask value above 0 go to Pass; all others go to Fail. Both outputs keep the original order and the entries stay whole.

A missing mask value counts as 0, so elements past the end of the mask go to Fail. A point mask entry is read by its first value.

The two outputs together always hold every input element once. Use Pass and Fail to apply different treatments to two groups, then rejoin them with a merge node. The ScriptVal and JSON versions give the same values; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="treat-two-groups-differently" label="Treat two groups differently" default>

```
vScriptValLogicGroupByExpr.Output -> vScriptValLogicPartition.Mask
vScriptValPointsOnGrid.Output -> vScriptValLogicPartition.Input
vScriptValLogicPartition.Pass -> vScriptValShapeRender.ArrayPoint
vScriptValLogicPartition.Fail -> vScriptValTranslate.ArrayA
```

</TabItem>
<TabItem value="render-the-failing-points" label="Render the failing points">

```
vScriptValLogicCompare.Output -> vScriptValLogicPartition.Mask
vScriptValLogicPartition.Fail -> vScriptValShapeRender.ArrayPoint
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValLogicDeleteByMask">vScriptValLogicDeleteByMask</a>
  <a className="node-chip" href="./vScriptValLogicSelect">vScriptValLogicSelect</a>
  <a className="node-chip" href="./vScriptValLogicGroupByExpr">vScriptValLogicGroupByExpr</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
