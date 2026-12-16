---
sidebar_position: 1
title: vHTML_OGrafManifest
description: "Shows an OGraf v1 Action Bar manifest and compatibility panel in the Inspector."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vHTML_OGrafManifest

Shows an OGraf v1 Action Bar manifest and compatibility panel in the Inspector.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / HTML</span>
  <span className="node-badge">HTML</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/html/vHTML_OGrafManifest.png" alt="vHTML_OGrafManifest node" />
</div>

Passes the image through unchanged and draws an HTML panel that explains the OGraf v1 action bar timing. Four frame numbers set the steps shown.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| IN / Step 1 ends | Integer | `35` | Frame at which Step 1 ends in the panel text. Default 35. |
| Final HOLD ends | Integer | `98` | Frame at which the final HOLD ends. Default 98. |
| Data swaps | Integer | `123` | Frame at which data swaps. Default 123. |
| UPDATE ends | Integer | `130` | Frame at which UPDATE ends. Default 130. |
| Input | Image | `—` | Image that the result is drawn onto. |

<details>
<summary>Read the full description</summary>

HTML_OGrafManifest is an Inspector reference panel. It describes the OGraf v1 action bar: steps are paused on-air states, the first play enters Step 1, and later plays run to the next one. The panel text is rebuilt from four frame controls.

IN / Step 1 ends defaults to 35, Final HOLD ends to 98, Data swaps to 123 and UPDATE ends to 130. Values are rounded to whole frames. These numbers only change the panel text.

The Input image is passed to Output unchanged. With no input image, the output is an empty image of the same format.

</details>

## Example Connections

<Tabs>
<TabItem value="keep-the-panel-in-a-comp" label="Keep the panel in a comp" default>

```
Background.Output -> vHTML_OGrafManifest.Input
vHTML_OGrafManifest.Output -> MediaOut1.Input
```

</TabItem>
<TabItem value="beside-the-loader" label="Beside the loader">

```
vHTML_OGrafManifest.Output -> MediaOut1.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vHTML_UIControl_Hero">vHTML_UIControl_Hero</a>
  <a className="node-chip" href="./vHTML_UIControl_Color">vHTML_UIControl_Color</a>
  <a className="node-chip" href="../../array/Utility/vArrayInfo">vArrayInfo</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
