---
sidebar_position: 3
title: vHTML_UIControl_Hero
description: "Inspector panel with a row of scrolling preview images."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vHTML_UIControl_Hero

Inspector panel with a row of scrolling preview images.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / HTML</span>
  <span className="node-badge">HTML</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/html/vHTML_UIControl_Hero.png" alt="vHTML_UIControl_Hero node" />
</div>

Draws an image strip in the Inspector. Scroll Images moves the strip along. The Input image is passed through.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Scroll Images | Integer | `0.0` | Rotates the list of preview images. Minimum 0, default 0. |
| Input | Image | `—` | Image that the result is drawn onto. |

<details>
<summary>Read the full description</summary>

HTML_UIControl_Hero builds an HTML table of preview images in the Inspector. Scroll Images (default 0) rotates the list of images, so a higher value moves the strip along and brings other images to the front.

The first image in the rotated list is shown large and the others as a row of smaller thumbnails. The images are fixed in the fuse, so the control only changes which are shown and in what order.

The Input image is passed to Output without changes. The node is a panel for the Inspector, not an image tool.

</details>

## Example Connections

<Tabs>
<TabItem value="panel-in-a-comp" label="Panel in a comp" default>

```
Background.Output -> vHTML_UIControl_Hero.Input
vHTML_UIControl_Hero.Output -> MediaOut1.Input
```

</TabItem>
<TabItem value="beside-the-manifest" label="Beside the manifest">

```
vHTML_UIControl_Hero.Output -> vHTML_OGrafManifest.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vHTML_UIControl_Color">vHTML_UIControl_Color</a>
  <a className="node-chip" href="./vHTML_OGrafManifest">vHTML_OGrafManifest</a>
  <a className="node-chip" href="../../array/Utility/vArrayInfo">vArrayInfo</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
