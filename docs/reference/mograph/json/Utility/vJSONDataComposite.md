---
sidebar_position: 3
title: vJSONDataComposite
description: "Passes an image through and forces connected data branches to cook every frame."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vJSONDataComposite

Passes an image through and forces connected data branches to cook every frame.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / JSON</span>
  <span className="node-badge">JSON</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/json/vJSONDataComposite.png" alt="vJSONDataComposite node" />
</div>

Image goes straight through. Data A and Data B are forwarded only while Force Data Cook is on.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Force Data Cook | Integer | `1` | Reads Data A and Data B and passes them on when on. Default on. |
| Image | Image | `—` | Image passed through unchanged. |
| Data A | Text | `—` | First data branch to keep cooking. |
| Data B | Text | `—` | Second data branch to keep cooking. |

<details>
<summary>Read the full description</summary>

DataComposite outputs its Image input unchanged. Its purpose is to give data-only branches a path to an image output, so Fusion evaluates them every frame instead of skipping them.

With Force Data Cook on (default), Data A and Data B are read and passed to their outputs. With it off, both outputs are empty text and the data branches are not evaluated.

The data inputs are cleared when the node is added to the flow and when the comp is saved, so no data is stored in the file. Place it before a Saver or Media Out to make data nodes render in a script or render job. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="force-a-data-branch-to-cook" label="Force a data branch to cook" default>

```
vJSONPointsOnGrid.Output -> vJSONDataComposite.DataA
vJSONDataComposite.OutDataA -> vJSONCameraProjection.ArrayA
```

</TabItem>
<TabItem value="two-branches" label="Two branches">

```
vJSONPointsOnCircle.Output -> vJSONDataComposite.DataB
vJSONDataComposite.OutDataB -> vJSONLogicCount.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vJSONInfo">vJSONInfo</a>
  <a className="node-chip" href="../ShapeRender/vJSONShapeRender">vJSONShapeRender</a>
  <a className="node-chip" href="./vJSONAppendGroup">vJSONAppendGroup</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
