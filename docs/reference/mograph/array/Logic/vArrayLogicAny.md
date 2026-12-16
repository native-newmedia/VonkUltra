---
sidebar_position: 3
title: vArrayLogicAny
description: "Outputs 1 when any element is above 0, and passes the input through only then."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayLogicAny

Outputs 1 when any element is above 0, and passes the input through only then.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / Array</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/array/vArrayLogicAny.png" alt="vArrayLogicAny node" />
</div>

Checks an array for at least one value above 0. Output holds [1] or [0]; Passthrough holds the input or an empty array.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | DATATYPE | `—` | Array to test. |

<details>
<summary>Read the full description</summary>

LogicAny scans the input for a value above 0. Output is the one-element array [1] when one is found and [0] otherwise. A point entry is tested by its first value.

The second output, Passthrough, returns the original array when the test is true and an empty array when it is false. Use it to stop data from flowing when a condition does not hold.

An empty input gives [0] and an empty Passthrough.

Output and Passthrough are evaluated together from the same test. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="only-render-when-a-mask-has-a-hit" label="Only render when a mask has a hit" default>

```
vArrayLogicCompare.Output -> vArrayLogicAny.Input
vArrayLogicAny.Passthrough -> vArrayMergeTrim.Array1
```

</TabItem>
<TabItem value="flag-and-passthrough" label="Flag and passthrough">

```
vArrayLogicCompare.Output -> vArrayLogicAny.Input
vArrayLogicAny.Output -> vArrayLogicCount.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayLogicAll">vArrayLogicAll</a>
  <a className="node-chip" href="./vArrayLogicCount">vArrayLogicCount</a>
  <a className="node-chip" href="./vArrayLogicOR">vArrayLogicOR</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
