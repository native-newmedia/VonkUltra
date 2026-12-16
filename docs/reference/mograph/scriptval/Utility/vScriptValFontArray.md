---
sidebar_position: 4
title: vScriptValFontArray
description: "Build a table of fonts with style, size and probability."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValFontArray

Build a table of fonts with style, size and probability.

<div className="node-badge-row">
  <span className="node-badge">Mograph / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/scriptval/vScriptValFontArray.png" alt="vScriptValFontArray node" />
</div>

Collects up to 6 fonts. Each enabled font is written to a ScriptVal table with its style, size and probability, which downstream tools use to pick fonts.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Font Size | Float | `0.1` | — |
| Enable Font N | Float | `Varies by N` | Includes font N in the output when on. On for font 1, off for the others. Up to 6 fonts. |
| Font N | Text | `—` | Font name for font N. |
| Style N | Text | `—` | Font style file for font N. |
| Probability N | Float | `0.0` | Probability weight stored with font N in the output. Slider 0 to 1, default 0. |




{/*
Rendered from content-pipeline record (imported). Some parameter text is pending.
*/}
