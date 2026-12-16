---
sidebar_position: 4
title: vArrayRandomShape
description: "Generates random library shapes, characters, letters or integers as shapes."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayRandomShape

Generates random library shapes, characters, letters or integers as shapes.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / Array</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/array/vArrayRandomShape.png" alt="vArrayRandomShape node" />
</div>

Makes a list of Array length random items and outputs them as shapes. Generate Random chooses the kind of item.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Generate Random →  | Dropdown | `Character` | None, Shapes, Character, Letter, or Integer. |
| Shape Type | Dropdown | `Ticks` | None, Ticks, Lines, Frames, Symbols, or Others. |
| Array length | Integer | `2` | Number of generated items. |
| Seed | Float | `0` | Random seed. |
| Shape Scale | Float | `0.05` | Scale of generated shapes. |

<details>
<summary>+18 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Shape Rotation | Float | `0.0` | Rotation of generated shapes in degrees. |
| Font Select | Dropdown | `Use Font` | Use Font. |
| Font | Text | `—` | Font family. |
| Style | Text | `—` | Font style. |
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
| ScriptVal Font | ScriptVal | `—` | Font table, for example from FontArray. Overrides the Font control when connected. |
| ScriptVal Text | ScriptVal | `—` | Text items as a ScriptVal table. |
| Text | Text | `—` | Text input. |

</details>

<details>
<summary>Read the full description</summary>

RandomShape produces Array length items (default 2) using the Seed. Generate Random is None, Shapes, Character (default), Letter or Integer. Shapes uses the library chosen by Shape Type with Shape Scale (default 0.05) and Shape Rotation.

Character, Letter and Integer items are turned into text shapes with the Font, Style and Size (default 0.08) settings. Character Spacing, Letter Case (NONE, UPPER, LOWER), Justification, the adjustments and an optional box background control the layout.

The same seed gives the same result. A seed above 0 also shuffles the order of the shapes. Fonts can come from the ScriptVal Font input, for example from FontArray. The ScriptVal and JSON versions give the same results; only the socket data type differs.

</details>

## Example Connections

<Tabs>
<TabItem value="random-characters-at-points" label="Random characters at points" default>

```
vArrayRandomShape.OutputValShape -> vArrayShapeRender.ArrayShape
vArrayPointsOnGrid.Output -> vArrayShapeRender.ArrayPoint
```

</TabItem>
<TabItem value="use-fonts-from-fontarray" label="Use fonts from FontArray">

```
vArrayFontArray.Output -> vArrayRandomShape.ScriptValFont
vArrayRandomShape.OutputValShape -> vArrayShapeRender.ArrayShape
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayShapeText">vArrayShapeText</a>
  <a className="node-chip" href="../Utility/vArrayFontArray">vArrayFontArray</a>
  <a className="node-chip" href="./vArrayCustom2DShapes">vArrayCustom2DShapes</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
