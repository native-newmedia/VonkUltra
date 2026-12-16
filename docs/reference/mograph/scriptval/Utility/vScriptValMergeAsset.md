---
sidebar_position: 6
title: vScriptValMergeAsset
description: "Joins asset lists from several inputs and shows their geometry statistics."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValMergeAsset

Joins asset lists from several inputs and shows their geometry statistics.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValMergeAsset.png" alt="vScriptValMergeAsset node" />
</div>

Collects the connected asset inputs into one list. An Info list on the node shows statistics of the geometry.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Which | Integer | `—` | Number of inputs in use. Minimum 1, grows as inputs are connected. |
| Input 1 | DATATYPE | `—` | First asset input. More inputs appear as the last one is connected. |
| Display Lines | Integer | `20` | Number of rows shown in the Info list. |
| Info | ScriptVal | `—` | Read-only geometry statistics of the connected assets. |
| ScriptValN | ScriptVal | `—` | Asset input N. A new input appears when the last one is connected. |

<details>
<summary>Read the full description</summary>

MergeAsset reads each connected input as an asset (for example from RenderAsset) and puts them into one list in socket order. Inputs that cannot be read are skipped.

The node starts with one input. Connecting the last visible input adds another, up to 64. Which holds the number of inputs.

The Info list shows the geometry statistics of the assets it collected. Display Lines (default 20, range 1 to 100) sets how many rows are visible. Use it to combine assets before a render node. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="combine-two-assets" label="Combine two assets" default>

```
vScriptValLocatorAsset.Output -> vScriptValMergeAsset.Array1
vScriptValMergeAsset.Output -> vScriptValRenderAsset.Input
```

</TabItem>
<TabItem value="merged-assets-to-a-render" label="Merged assets to a render">

```
vScriptValMergeAsset.Output -> vScriptValRenderAsset.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="../ShapeRender/vScriptValRenderAsset">vScriptValRenderAsset</a>
  <a className="node-chip" href="../Create/vScriptValLocatorAsset">vScriptValLocatorAsset</a>
  <a className="node-chip" href="./vScriptValAppendGroup">vScriptValAppendGroup</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
