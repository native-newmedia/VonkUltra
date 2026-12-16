---
sidebar_position: 20
title: vScriptValGenerateText
description: "Generate an array of random text items, such as words, names, numbers, colors or lorem ipsum, from a seed."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValGenerateText

Generate an array of random text items, such as words, names, numbers, colors or lorem ipsum, from a seed.

<div className="node-badge-row">
  <span className="node-badge node-badge--intermediate">Intermediate</span>
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValGenerateText.png" alt="vScriptValGenerateText node" />
</div>

vScriptValGenerateText outputs an array of text strings. Generate Random picks the kind of text, Array length sets how many items are made, and Seed makes the result repeatable. Lorem ipsum mode builds text of a chosen length instead.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Generate Random →  | Dropdown | `Lorem ipsum` | Kind of text to generate. Male name, Male name w/last and Name w/last give a male first name, a male first and last name, and a first and last name. Default Lorem ipsum. |
| Array length | Integer | `1` | Number of items to generate. Hidden in Lorem ipsum mode. Minimum 0, default 1. |
| Seed | Float | `0` | Seed of the random generator. Hidden in Lorem ipsum mode. Default 0. |
| Select Mode →  | Dropdown | `none` | Used by Lorem ipsum. Chooses characters, words, sentences or paragraphs, or none. Default none. |
| Character Count | Integer | `10` | Used by Lorem ipsum with Characters. Number of items, and length in characters of the longest. Minimum 0, default 10. |

<details>
<summary>+5 more parameters</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| Word Count | Integer | `5` | Used by Lorem ipsum with Words. Number of items, and length in words of the longest. Minimum 0, default 5. |
| Sentence Count | Integer | `1` | Used by Lorem ipsum with Sentences. Number of items, and length in sentences of the longest. Minimum 0, default 1. |
| Paragraph Count | Integer | `1` | Used by Lorem ipsum with Paragraphs. Number of items, and length in paragraphs of the longest. Minimum 0, default 1. |
| Letter Case | Dropdown | `NONE` | Letter Case of every item, NONE, UPPER or LOWER. Default NONE. |
| Text | ScriptVal | `—` | Array of text items that Pick from input array chooses from. |

</details>

<details>
<summary>Read the full description</summary>

The node seeds a random generator with Seed and writes Array length items of the chosen kind. The kinds are None, Pick from input array, Lorem ipsum, Bool, Character, Word, Letter, Vowel, Hash, three integer types, rgb, rgba, hsl and hsla colors, ip, ipv4 and ipv6 addresses, Phone, Address, Street, String, Syllable, Shuffle and six name types: Name, Male name, Male name w/last, Name w/last, Female name and Female name w/last. Pick from input array chooses an item of the connected array for each output item.

Lorem ipsum, the default, ignores Array length and Seed and uses Select Mode: characters, words, sentences or paragraphs, with the matching count control. Item n has n units, up to that count. Select Mode none, the default, gives an empty array. Letter Case then converts every item to upper or lower case.

</details>

## Example Connections

<Tabs>
<TabItem value="pick-random-items-from-a-list" label="Pick random items from a list" default>

```
vScriptValRandom.Output -> vScriptValGenerateText.Text
```

</TabItem>
<TabItem value="generate-text-and-write-it-as-xyz-text" label="Generate text and write it as XYZ text">

```
vScriptValGenerateText.OutputValData -> vScriptValToXYZ.ArrayA
```

</TabItem>
</Tabs>

## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValTextFont">vScriptValTextFont</a>
  <a className="node-chip" href="./vScriptValCreateFont">vScriptValCreateFont</a>
  <a className="node-chip" href="./vScriptValRandom">vScriptValRandom</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
