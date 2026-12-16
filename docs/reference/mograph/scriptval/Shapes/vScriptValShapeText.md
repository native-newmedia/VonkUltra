---
sidebar_position: 5
title: vScriptValShapeText
description: "Creates text shapes from a Text input or from random text."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValShapeText

Creates text shapes from a Text input or from random text.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValShapeText.png" alt="vScriptValShapeText node" />
</div>

Turns a text string into shapes with font, size, case, justification and an optional box background. Generate Random can create text instead of reading the input.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Generate Random →  | Dropdown | `Bool` | None, Pick from input Array, Pick from input Text, Bool, Character, Word, Letter, Vowel, Name, Male name, Female name, Hash, Integer, rgb, rgba, hsl, hsla, ip, ipv4, ipv6, Phone, Address, Street, String, Syllable, Shuffle, and the name variants. |
| Array length | Integer | `2` | Number of generated items. |
| Seed | Float | `0` | Random seed. |
| Font Select | Dropdown | `Use Font` | Use Font or Use Front Array (font array from the ScriptVal Font input). |
| Font | Text | `—` | Font family. Hidden when the font array is used. |

<details>
<summary>+16 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Style | Text | `—` | Font style. Hidden when the font array is used. |
| Font Select Probability | Float | `0` | Weight used when picking a font from the Font Array. Range 0 to 1, default 0. |
| Size | Float | `0.08` | Text size. |
| Character Spacing | Float | `0.0` | Extra spacing between characters. |
| Letter Case | Dropdown | `NONE` | NONE, UPPER, or LOWER. |
| Justification | Dropdown | `Center` | Left, Center, or Right. |
| Horizontal Adjustment | Float | `0.0` | Horizontal text offset. |
| Vertical Adjustment | Float | `0.0` | Vertical text offset. |
| Show Box Background | Integer | `0.0` | Draws a box behind each text item. |
| Box Padding | Float | `0.5` | Space between text and box. |
| Box Vertical Adjustment | Float | `0.0` | Vertical box offset. |
| Box Round Corners | Float | `0.01` | Corner radius of the box. |
| Pos Adjustment | Float | `0.0` | Position offset of the items. |
| ScriptVal Font | ScriptVal | `—` | Font table, for example from FontArray. |
| ScriptVal Text | ScriptVal | `—` | Text items as a ScriptVal table. |
| Text | Text | `—` | Text input. |

</details>

<details>
<summary>Read the full description</summary>

ShapeText builds shapes from text and outputs them as a ScriptVal shape table. The text comes from the Text input, a ScriptVal text input, or the Generate Random list, which offers picking from an array or text, words, names, numbers, colors, addresses and more.

Font Select chooses one Font or a Font Array, and Font Select Probability weights a pick from the array. Size defaults to 0.08. Character Spacing, Letter Case (NONE, UPPER, LOWER) and Justification (Left, Center, Right) shape the layout, with horizontal and vertical adjustments.

A box background can be added with padding, vertical adjustment and rounded corners. Seed and Array length control the random generation. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="labels-at-points" label="Labels at points" default>

```
vScriptValShapeText.OutputValShape -> vScriptValShapeRender.ArrayShape
vScriptValPointsOnGrid.Output -> vScriptValShapeRender.ArrayPoint
```

</TabItem>
<TabItem value="fonts-from-a-list" label="Fonts from a list">

```
vScriptValFontArray.Output -> vScriptValShapeText.ScriptValFont
vScriptValShapeText.OutputValShape -> vScriptValShapeRender.ArrayShape
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValRandomShape">vScriptValRandomShape</a>
  <a className="node-chip" href="../Utility/vScriptValFontArray">vScriptValFontArray</a>
  <a className="node-chip" href="../ShapeRender/vScriptValRenderTextPath">vScriptValRenderTextPath</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
