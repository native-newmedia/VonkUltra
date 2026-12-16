---
sidebar_position: 16
title: vScriptValRenderTextHighlighter
description: "Draws text with highlight boxes behind a range of words."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValRenderTextHighlighter

Draws text with highlight boxes behind a range of words.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValRenderTextHighlighter.png" alt="vScriptValRenderTextHighlighter node" />
</div>

Lays out text with a font or font array, draws a background box behind each word in a Start to Stop range and draws the text on top.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Font Select | Dropdown | `Use Font` | Use Font, or Use Front Array (fonts from the font array input). |
| Font | Text | `—` | Font family. |
| Style | Text | `—` | Font style. |
| Styled Text | Text | `—` | Text to highlight. |
| Start | Float | `0` | First entry of the range. |

<details>
<summary>+29 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| End | Float | `1.0` | Last character of the highlight range. |
| Start | Integer | `1` | First entry of the range. |
| Stop | Integer | `1` | Last word of the range. |
| Offset Range | Integer | `0` | Added to Start and Stop. |
| Letter Case | Dropdown | `NONE` | NONE, UPPER, or LOWER. |
| Size | Float | `0.03` | Text size. |
| Character Spacing | Float | `0.0` | Extra spacing between characters. |
| Line Spacing | Float | `0.0` | Extra spacing between lines. |
| Width | Float | `0` | Width used to shift the text start for the justification. Does not wrap the text. Default 0. |
| Height | Float | `0` | Height used to shift the text for the vertical justification. Default 0. |
| Horizontal Justification | Dropdown | `LEFT` | Left, Center or Right. Moves the text start by half of Width. |
| Vertical Justification | Dropdown | `TOP` | Top, Center or Bottom. Top moves the text down by a quarter of Height. |
| Padding | Float | `0.15` | Space around the text. |
| Round Corners | Float | `0.0` | Corner radius of the boxes. |
| Padding Top-Bottom | Float | `0.0` | Vertical padding. |
| Padding Left-Right | Float | `0.025` | Horizontal padding. |
| Padding Y-Offset | Float | `-0.002` | Vertical offset of the box. |
| Red | Float | `1.0` | Color for the text. |
| Green | Float | `1.0` | Color for the text. |
| Blue | Float | `1.0` | Color for the text. |
| Alpha | Float | `1.0` | Color for the text. |
| Red | Float | `0.0` | Color for the text. |
| Green | Float | `0.0` | Color for the text. |
| Blue | Float | `1.0` | Color for the text. |
| Alpha | Float | `1.0` | Color for the text. |
| Draw on Transparent Background | Float | `0` | Draws on transparent black instead of the input image. |
| Position | Point | `—` | Position of the result. |
| Input | Image | `—` | Image that the result is drawn onto. |
| Data | ScriptVal | `—` | Data to process. |

</details>

<details>
<summary>Read the full description</summary>

RenderTextHighlighter draws Styled Text and a box behind each word. Start and Stop (both default 1) choose the first and last highlighted word. Offset Range moves both by a whole number. The range wraps around the word list, so values past the last word start again at the first.

Font Select chooses a single Font and Style, or a font array from the Data input. Start and End (0 to 1) cut the text by character position. Letter Case is None, Upper or Lower. Size defaults to 0.03.

Padding, Padding Top-Bottom, Padding Left-Right (default 0.025), Padding Y-Offset (default -0.002) and Round Corners shape the boxes. Color and Alpha set the text color and the Background Color and Alpha set the box color. Draw on Transparent Background clears the input. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="highlight-three-words" label="Highlight three words" default>

```
Background.Output -> vScriptValRenderTextHighlighter.Input
vScriptValRenderTextHighlighter.Output -> MediaOut1.Input
```

</TabItem>
<TabItem value="mixed-fonts" label="Mixed fonts">

```
vScriptValFontArray.Output -> vScriptValRenderTextHighlighter.ScriptVal
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValRenderTextPath">vScriptValRenderTextPath</a>
  <a className="node-chip" href="../Utility/vScriptValFontArray">vScriptValFontArray</a>
  <a className="node-chip" href="./vScriptValRenderWordPacker">vScriptValRenderWordPacker</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
