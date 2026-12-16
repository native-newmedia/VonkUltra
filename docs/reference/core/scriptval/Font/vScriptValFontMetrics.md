---
sidebar_position: 1
title: vScriptValFontMetrics
description: "Returns font measurements as a ScriptVal object."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vScriptValFontMetrics

Returns font measurements as a ScriptVal object.

<div className="node-badge-row">
  <span className="node-badge">Core / ScriptVal</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/scriptval/vScriptValFontMetrics.png" alt="vScriptValFontMetrics node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Font | Text | `—` | Font family name to measure, e.g. `Arial Black`. |
| Style | Text | `—` | Font style/weight, e.g. `Regular` or `Bold`. |
| Styled Text | Text | `—` | Sample text the metrics are measured against. |
| Size | Float | `0.1` | Font size used for the measurement. |

<details>
<summary>Read the full description</summary>

Sample output looks Sample output looks Sample output looks like: \&#123; FontMetrics = \&#123; TypeName = "TextStyleFontMetrics", CharWidthAverage = 0, UnderlineThickness = 123, TextExternalLeading = 0, TextInternalLeading = 0.0232686980609418, TypeNamePtr = "TextStyleFontMetrics*", TextDescent = 0.0175623268698061, Scale = 3610, TextAscent = 0.0624376731301939, FontSize = 0.1, CharWidthSpace = 0.0189196675900277 \&#125;, Font = "Arial Black", Text = "Hello", Style = "Regular", Size = 0.1 \&#125;

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vScriptValFromListFonts">vScriptValFromListFonts</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
