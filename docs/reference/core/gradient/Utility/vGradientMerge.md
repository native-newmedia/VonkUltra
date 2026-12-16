---
sidebar_position: 2
title: vGradientMerge
description: "Merge several Gradients into a single output."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vGradientMerge

Merge several Gradients into a single output.

<div className="node-badge-row">
  <span className="node-badge">Core / Gradient</span>
  <span className="node-badge">Gradient</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/gradient/vGradientMerge.png" alt="vGradientMerge node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Which | Integer | `—` | Internal control tracking how many Gradient inputs are currently connected. Not meant to be set manually. Every connected input is merged, regardless of this value. |
| Gradient1 | Gradient | `—` | The first gradient to merge. Connecting it reveals Gradient2 for the next one, and so on. |
| Show Dump | Integer | `0.0` | Prints the merged gradient to the console each frame. |
| GradientN | Gradient | `—` | Additional input. A new input is added each time the last one is connected. |



## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vGradientColorCount">vGradientColorCount</a>
  <a className="node-chip" href="./vGradientNormalizePosition">vGradientNormalizePosition</a>
  <a className="node-chip" href="./vGradientSlice">vGradientSlice</a>
  <a className="node-chip" href="./vGradientSort">vGradientSort</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
