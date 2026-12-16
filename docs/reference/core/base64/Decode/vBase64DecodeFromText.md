---
sidebar_position: 1
title: vBase64DecodeFromText
description: "Base64 decodes text from a Fusion Text object."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vBase64DecodeFromText

Base64 decodes text from a Fusion Text object.

<div className="node-badge-row">
  <span className="node-badge">Core / Base64</span>
  <span className="node-badge">Base64</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/base64/vBase64DecodeFromText.png" alt="vBase64DecodeFromText node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Text | Text | `—` | Base64-encoded text block to decode back to plain ASCII. |
| Show Input | Integer | `0.0` | Reveals the Text control so it can be sourced from an external Text node connection. |

<details>
<summary>Read the full description</summary>

A Base64 formatted block of text is converted back into plain ASCII text that can be passed downstream via a text data type. The "Text" field is used to specify a block of text that is currently Base64 encoded. The "Show Input" checkbox allows you to source the Text information from an external Text based data node connection.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vBase64DecodeImageFromFile">vBase64DecodeImageFromFile</a>
  <a className="node-chip" href="./vBase64DecodeImageFromText">vBase64DecodeImageFromText</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
