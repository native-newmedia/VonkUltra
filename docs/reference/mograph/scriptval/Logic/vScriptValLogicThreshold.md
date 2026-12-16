---
sidebar_position: 15
title: vScriptValLogicThreshold
description: "Outputs 1 where a value is above Threshold, otherwise 0."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValLogicThreshold

Outputs 1 where a value is above Threshold, otherwise 0.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValLogicThreshold.png" alt="vScriptValLogicThreshold node" />
</div>

Compares each input value with Threshold and returns a 0/1 mask of the same length.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Threshold | Float | `0` | Values above this give 1. Slider 0 to 1, default 0. |
| Input | DATATYPE | `—` | Array of numbers or points. |

<details>
<summary>Read the full description</summary>

LogicThreshold tests every element against the Threshold value, default 0. A value greater than Threshold gives 1; a value equal to or below it gives 0. A point entry is tested by its first value.

The output has the same length as the input. Threshold is a slider from 0 to 1 but accepts any number.

The test is strictly greater than. For other operators use LogicCompare, and to filter by a range use LogicBetween. The ScriptVal and JSON versions give the same values; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="keep-values-above-a-level" label="Keep values above a level" default>

```
vScriptValLogicThreshold.Output -> vScriptValLogicDeleteByMask.Mask
vScriptValList.Output -> vScriptValLogicDeleteByMask.Input
```

</TabItem>
<TabItem value="count-values-above-a-level" label="Count values above a level">

```
vScriptValList.Output -> vScriptValLogicThreshold.Input
vScriptValLogicThreshold.Output -> vScriptValLogicCount.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValLogicCompare">vScriptValLogicCompare</a>
  <a className="node-chip" href="./vScriptValLogicBetween">vScriptValLogicBetween</a>
  <a className="node-chip" href="./vScriptValLogicNOT">vScriptValLogicNOT</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
