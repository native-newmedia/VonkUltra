---
sidebar_position: 7
title: vScriptValLogicCount
description: "Counts the elements above 0 and passes the input through."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValLogicCount

Counts the elements above 0 and passes the input through.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValLogicCount.png" alt="vScriptValLogicCount node" />
</div>

Outputs the number of elements above 0 as a one-element array. Passthrough returns the input unchanged.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | DATATYPE | `—` | Array to count. Elements above 0 are counted. |

<details>
<summary>Read the full description</summary>

LogicCount counts the elements of the input that are above 0 and returns the count as [count]. Zero and negative values are not counted. A point entry is tested by its first value.

The Passthrough output returns the input array unchanged, so the node can sit in the middle of a chain.

Typical input is a mask from LogicCompare, which turns the node into a hit counter.

Count is an ordinary one-element array, so it can drive a number input after conversion, for example to set how many items a later node should build.

</details>

## Example Connections

<Tabs>
<TabItem value="count-mask-hits" label="Count mask hits" default>

```
vScriptValLogicCompare.Output -> vScriptValLogicCount.Input
```

</TabItem>
<TabItem value="count-and-keep-going" label="Count and keep going">

```
vScriptValLogicCompare.Output -> vScriptValLogicCount.Input
vScriptValLogicCount.Passthrough -> vScriptValLogicDeleteByMask.Mask
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValLogicAny">vScriptValLogicAny</a>
  <a className="node-chip" href="./vScriptValLogicAll">vScriptValLogicAll</a>
  <a className="node-chip" href="./vScriptValLogicCompare">vScriptValLogicCompare</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
