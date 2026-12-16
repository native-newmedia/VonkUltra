---
sidebar_position: 4
title: vScriptValFontArray
description: "Lists up to six fonts with style, size and probability."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValFontArray

Lists up to six fonts with style, size and probability.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValFontArray.png" alt="vScriptValFontArray node" />
</div>

Outputs a table of the enabled fonts. Each entry holds its index, font, style, size, probability and enabled flag.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Font Size | Float | `0.1` | Size stored in every entry. Slider 0.01 to 1, default 0.1. |
| Enable Font N | Float | `Varies by N` | Includes font N in the output when on. On for font 1, off for the others. Up to 6 fonts. |
| Font N | Text | `—` | Font name for font N. |
| Style N | Text | `—` | Font style file for font N. |
| Probability N | Float | `0.0` | Probability weight stored with font N in the output. Slider 0 to 1, default 0. |

<details>
<summary>Read the full description</summary>

FontArray has six font slots. Each slot has Enable Font, Font, Style and Probability controls. Only Enable Font 1 is on by default. The output table lists the enabled fonts in slot order.

Font Size (default 0.1) is shared by all fonts. The table also holds TotalFonts (6), EnabledFontCount and FontSize. If Fusion has not scanned its fonts yet, the node scans the font folders first.

Probability is stored in each entry, default 0. This node does not choose fonts by it. A later node that reads the table decides how to use the value. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="font-list-into-text-tools" label="Font list into text tools" default>

```
vScriptValFontArray.Output -> vScriptValShapeText.ScriptValFont
```

</TabItem>
<TabItem value="check-the-table" label="Check the table">

```
vScriptValFontArray.Output -> vScriptValInfo.ArrayA
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="../Shapes/vScriptValShapeText">vScriptValShapeText</a>
  <a className="node-chip" href="../ShapeRender/vScriptValRenderTextPath">vScriptValRenderTextPath</a>
  <a className="node-chip" href="../ShapeRender/vScriptValRenderWordPacker">vScriptValRenderWordPacker</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
