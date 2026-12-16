---
sidebar_position: 5
title: vScriptValInfo
description: "Shows the length, minimum and maximum of an array and passes it on."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValInfo

Shows the length, minimum and maximum of an array and passes it on.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValInfo.png" alt="vScriptValInfo node" />
</div>

Outputs the array unchanged and its length, minimum and maximum as numbers. The same values appear in an info line on the node.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | DATATYPE | `—` | Data to process. |

<details>
<summary>Read the full description</summary>

Info reads an array and reports how many entries it has. Length is the entry count. Min and Max are numbers.

For a list of points, Min and Max are the lowest and highest X value. For a list of plain numbers they are the lowest and highest number. Any other content gives 0 for both, and so does an empty array.

The array itself is passed through on Output. The info line on the node shows the three values, which helps while building a graph. Min and Max do not look at Y or Z. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="read-the-size-of-a-set" label="Read the size of a set" default>

```
vScriptValPointsOnGrid.Output -> vScriptValInfo.ArrayA
vScriptValInfo.Output -> vScriptValCameraProjection.ArrayA
```

</TabItem>
<TabItem value="length-drives-another-node" label="Length drives another node">

```
vScriptValInfo.length -> vScriptValLogicThreshold.Threshold
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="../Logic/vScriptValLogicCount">vScriptValLogicCount</a>
  <a className="node-chip" href="../Logic/vScriptValLogicBetween">vScriptValLogicBetween</a>
  <a className="node-chip" href="./vScriptValSlicer">vScriptValSlicer</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
