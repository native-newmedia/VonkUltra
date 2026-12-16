---
sidebar_position: 18
title: vScriptValRenderWordPacker
description: "Fills a letter outline with packed words."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValRenderWordPacker

Fills a letter outline with packed words.

<div className="node-badge-row">
  <span className="node-badge node-badge--advanced">Advanced</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValRenderWordPacker.png" alt="vScriptValRenderWordPacker node" />
</div>

Takes outline points grouped per letter and places words inside each outline without overlap, then draws the words.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| GlobalScale | Float | `0.1` | Overall size. |
| Horizontal Adjustment | Float | `0.0` | Horizontal offset. |
| Vertical Adjustment | Float | `0` | Vertical offset. |
| Number of Rectangles | Integer | `1000` | Largest number of words to place. Default 1000. |
| Grid Size | Integer | `30` | Resolution of the fill grid. |

<details>
<summary>+16 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Resolution | Float | `5` | Sampling resolution of the fill. |
| Spacing | Float | `—` | Space between the packed items. |
| Font Select | Dropdown | `Use Font` | Use Font, or Use Front Array (fonts from the font array input). |
| Font | Text | `—` | Font family. |
| Size | Float | `1.0` | Text size. |
| Style | Text | `—` | Font style. |
| Character Spacing | Float | `0.05` | Extra spacing between characters. |
| Fit Scale  | Integer | `1` | Scales each word to fit. |
| Red | Float | `1.0` | Color for the text. |
| Green | Float | `0.9` | Color for the text. |
| Blue | Float | `0.6` | Color for the text. |
| Data | Text | `—` | Words to pack. |
| Input | Image | `—` | Image that the result is drawn onto. |
| ScriptVal Text | ScriptVal | `—` | Outline points per letter, as a list. |
| Text Groups | ScriptVal | `—` | List with the number of outline points in each letter. |
| ScriptVal Font | ScriptVal | `—` | Font array used when Font Select is Use Font Array. |

</details>

<details>
<summary>Read the full description</summary>

RenderWordPacker works like RenderShapePacker but places words. Data is a comma separated word list (a default list is used when it is empty). Text Groups splits the outline points per letter. Each outline is fitted to a Grid Size grid (default 30) and words are placed without overlap, up to Number of Rectangles (default 1000).

Resolution (default 5) and Spacing set the placement step and the line spacing. Font Select chooses one Font and Style or a font array from the ScriptVal Font input. Size defaults to 1 and Fit Scale to 1. Character Spacing defaults to 0.05.

GlobalScale (default 0.1) and the Horizontal and Vertical Adjustment controls place the result. Text Red, Green and Blue set the word color. The words are drawn on the Input image. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="fill-letters-with-words" label="Fill letters with words" default>

```
vScriptValFromPolylineMulti.Output -> vScriptValRenderWordPacker.ScriptValtext
vScriptValRenderWordPacker.Output -> MediaOut1.Input
```

</TabItem>
<TabItem value="mixed-fonts" label="Mixed fonts">

```
vScriptValFontArray.Output -> vScriptValRenderWordPacker.ScriptValFont
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValRenderShapePacker">vScriptValRenderShapePacker</a>
  <a className="node-chip" href="../Utility/vScriptValFontArray">vScriptValFontArray</a>
  <a className="node-chip" href="./vScriptValRenderTextPath">vScriptValRenderTextPath</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
