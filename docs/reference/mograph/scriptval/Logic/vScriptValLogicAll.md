---
sidebar_position: 2
title: vScriptValLogicAll
description: "Outputs the input unchanged when no element is 0, otherwise a single 0."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValLogicAll

Outputs the input unchanged when no element is 0, otherwise a single 0.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValLogicAll.png" alt="vScriptValLogicAll node" />
</div>

Checks an array for zeros. If the array is not empty and has no element equal to 0, the output is the input; otherwise the output is [0].

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | DATATYPE | `—` | Array to test. |

<details>
<summary>Read the full description</summary>

LogicAll tests whether every element of the input is non-zero. When it is, the output is the original array. When any element is 0, or the input is empty, the output is the one-element array [0].

The test is "not equal to 0", so negative values pass. This differs from LogicAny, which tests "above 0". A point entry is tested by its first value.

Use it as a gate: connect a mask or values and pass the data on only when every element is set.

The one-element [0] result is also what a following node sees when the gate is closed, so tools that need points will receive a single value rather than an empty list.

</details>

## Example Connections

<Tabs>
<TabItem value="gate-points-on-a-mask" label="Gate points on a mask" default>

```
vScriptValLogicCompare.Output -> vScriptValLogicAll.Input
vScriptValLogicAll.Output -> vScriptValMergeTrim.Array1
```

</TabItem>
<TabItem value="count-then-gate" label="Count then gate">

```
vScriptValLogicCompare.Output -> vScriptValLogicAll.Input
vScriptValLogicAll.Output -> vScriptValLogicCount.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValLogicAny">vScriptValLogicAny</a>
  <a className="node-chip" href="./vScriptValLogicCount">vScriptValLogicCount</a>
  <a className="node-chip" href="./vScriptValLogicAND">vScriptValLogicAND</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
