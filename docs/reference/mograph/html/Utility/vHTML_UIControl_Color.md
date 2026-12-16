---
sidebar_position: 2
title: vHTML_UIControl_Color
description: "Inspector color palette panel that outputs its colors as hex text."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vHTML_UIControl_Color

Inspector color palette panel that outputs its colors as hex text.

<div className="node-badge-row">
  <span className="node-badge node-badge--beginner">Beginner</span>
  <span className="node-badge">Mograph / HTML</span>
  <span className="node-badge">HTML</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/html/vHTML_UIControl_Color.png" alt="vHTML_UIControl_Color node" />
</div>

Draws a color palette in the Inspector with hue, saturation and brightness bars and outputs the palette colors as hex text.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Cycle  Colors | Integer | `1` | Steps through the stored palettes. Minimum 1, default 1. |
| Hue Color | Float | `0.0` | Hue position of the marker, 0 to 1 over the hue bar. Default 0. |
| Saturation | Float | `0.0` | Saturation position of the marker, -1 to 1. Default 0. |
| Brightness | Float | `0.0` | Brightness position of the marker, -1 to 1. Default 0. |

<details>
<summary>Read the full description</summary>

HTML_UIControl_Color shows a palette of colors as an HTML panel. Hue Color, Saturation and Brightness each draw a bar and a marker, and Cycle Colors steps through the palettes stored in the fuse.

The node creates a 512 by 512 black image on Output and writes the palette colors as hex text on OutputColor_1 to OutputColor_6. Use the hex text to drive text color or other color controls.

The panel is a visual aid only. Hue runs over 0 to 360 degrees; Saturation and Brightness run from -1 to 1 and default to 0.

</details>

## Example Connections

<Tabs>
<TabItem value="hex-color-into-a-text-tool" label="Hex color into a text tool" default>

```
vHTML_UIControl_Color.OutputColor_1 -> vArrayShapeText.text
```

</TabItem>
<TabItem value="image-output" label="Image output">

```
vHTML_UIControl_Color.Output -> MediaOut1.Input
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vHTML_UIControl_Hero">vHTML_UIControl_Hero</a>
  <a className="node-chip" href="./vHTML_OGrafManifest">vHTML_OGrafManifest</a>
  <a className="node-chip" href="../../array/Shapes/vArrayShapeText">vArrayShapeText</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
