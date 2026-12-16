---
sidebar_position: 8
title: vScriptValLogicDeleteByMask
description: "Keeps or deletes the elements where a mask is set."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValLogicDeleteByMask

Keeps or deletes the elements where a mask is set.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValLogicDeleteByMask.png" alt="vScriptValLogicDeleteByMask node" />
</div>

Filters Input with Mask. Mode chooses whether masked elements are kept or deleted, and Invert Mask flips the mask first.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Mode | Dropdown | `Keep Masked` | Keep Masked (default) or Delete Masked. |
| Invert Mask | Integer | `0` | Flips the mask before the filter. Default off. |
| Input | DATATYPE | `—` | Array to filter. |
| Mask | DATATYPE | `—` | Mask array. A value above 0 counts as set. |

<details>
<summary>Read the full description</summary>

LogicDeleteByMask walks the Input array and tests the Mask at the same index. A mask value above 0 counts as set. Mode "Keep Masked" (default) keeps set elements; "Delete Masked" removes them.

Invert Mask flips the mask before Mode is applied, so Invert with Keep Masked equals Delete Masked without Invert. Missing mask values count as 0.

Entries are kept whole and in order.

The mask and the input are read by index, so they must be built from the same source to line up. Entries beyond the end of the input are ignored.

</details>

## Example Connections

<Tabs>
<TabItem value="remove-points-that-fail-a-test" label="Remove points that fail a test" default>

```
vScriptValLogicCompare.Output -> vScriptValLogicDeleteByMask.Mask
vScriptValPointsOnGrid.Output -> vScriptValLogicDeleteByMask.Input
vScriptValLogicDeleteByMask.Output -> vScriptValCameraProjection.Input
```

</TabItem>
<TabItem value="keep-only-masked-points" label="Keep only masked points">

```
vScriptValLogicCompare.Output -> vScriptValLogicDeleteByMask.Mask
vScriptValLogicDeleteByMask.Output -> vScriptValShapeRender.ArrayPoint
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValLogicCompare">vScriptValLogicCompare</a>
  <a className="node-chip" href="./vScriptValLogicSelect">vScriptValLogicSelect</a>
  <a className="node-chip" href="./vScriptValLogicPartition">vScriptValLogicPartition</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
