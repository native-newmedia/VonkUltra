---
sidebar_position: 17
title: vScriptValRenderTextPath
description: "Places text along a path of points and draws the text and the path."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValRenderTextPath

Places text along a path of points and draws the text and the path.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValRenderTextPath.png" alt="vScriptValRenderTextPath node" />
</div>

Sets text along an array of XY points, using typed text or generated random strings, and draws the text and an optional path line.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Offset Text | Integer | `0` | Moves the text along the path. |
| Offset Text Y Pos | Float | `0` | Moves the text across the path. |
| Path Width | Float | `0.001` | Width of the path line. |
| Show Path | Integer | `1` | Draws the path. |
| Text Mode | Dropdown | `Generate` | Input text or Generate random text. |

<details>
<summary>+28 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Generate Random →  | Dropdown | `Bool` | Random text generator. Shown when Text Mode is Generate. |
| Array length | Integer | `1` | Number of generated items. Shown when Text Mode is Generate. |
| Seed | Float | `0` | Random seed. Shown when Text Mode is Generate. |
| Styled Text | Text | `—` | Text to place on the path. Shown when Text Mode is Input. |
| Font | Text | `—` | Font family. |
| Style | Text | `—` | Font style. |
| Size | Float | `0.03` | Text size. |
| Character Spacing | Float | `0.02` | Extra spacing between characters. |
| Letter Case | Dropdown | `NONE` | NONE, UPPER, or LOWER. |
| Justification | Dropdown | `Center` | Left, Center, or Right. |
| Horizontal Adjustment | Float | `0.0` | Horizontal adjustment of the text. Default 0. |
| Vertical Adjustment | Float | `0.0` | Vertical adjustment of the text. Default 0. |
| Show Box Background | Integer | `0.0` | Draws a box behind each text item. |
| Box Padding | Float | `0.5` | Space between text and box. Shown with Show Box Background. |
| Box Vertical Adjustment | Float | `0.0` | Vertical box offset. Shown with Show Box Background. |
| Box Round Corners | Float | `0.01` | Corner radius of the box. Shown with Show Box Background. |
| Red | Float | `1.0` | Color for the text. |
| Green | Float | `1.0` | Color for the text. |
| Blue | Float | `0.0` | Color for the text. |
| Alpha | Float | `1.0` | Color for the text. |
| Red | Float | `0` | Color for the text. |
| Green | Float | `0` | Color for the text. |
| Blue | Float | `0.3` | Color for the text. |
| Alpha | Float | `1.0` | Color for the text. |
| Position | Point | `—` | Center point used for the text layout. |
| Input | Image | `—` | Image that the result is drawn onto. |
| Input Text | Text | `—` | Text used by Text Mode Input, and by the Pick from Input Text generator. |
| Path | ScriptVal | `—` | Path as an array of XYZ points. |

</details>

<details>
<summary>Read the full description</summary>

RenderTextPath reads a path from the Path input and sets text along it. Text Mode is Input (uses Styled Text) or Generate. Generate builds Array length strings with the Generate Random list (None, Pick from Input Text, Bool, Word, Name, Hash, Integer, color, IP, Phone, Address and more), using Seed. The strings are joined by spaces.

Offset Text moves the text along the path and Offset Text Y Pos moves it off the path. Size defaults to 0.03 and Character Spacing to 0.02. Letter Case is None, Upper or Lower, and Justification is Left, Center or Right. Show Box Background adds a rounded box.

Show Path draws the path as a line with Path Width (default 0.001) and its own color and alpha. The image output is drawn on a transparent copy of the Input. OutputData returns the list of strings. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="text-along-a-line" label="Text along a line" default>

```
vScriptValLine.Output -> vScriptValRenderTextPath.ArrayPath
vScriptValRenderTextPath.Output -> MediaOut1.Input
```

</TabItem>
<TabItem value="random-words-on-a-path" label="Random words on a path">

```
vScriptValLine.Output -> vScriptValRenderTextPath.ArrayPath
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValRenderTextHighlighter">vScriptValRenderTextHighlighter</a>
  <a className="node-chip" href="../Create/vScriptValLine">vScriptValLine</a>
  <a className="node-chip" href="./vScriptValRenderWordPacker">vScriptValRenderWordPacker</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
