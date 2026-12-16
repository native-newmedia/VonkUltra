---
sidebar_position: 7
title: vArrayFromXML
description: "Creates a JSON array from XML."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vArrayFromXML

Creates a JSON array from XML.

<div className="node-badge-row">
  <span className="node-badge">Core / Array</span>
  <span className="node-badge">Array</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/array/vArrayFromXML.png" alt="vArrayFromXML node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | Text | `—` | XML text to convert into a JSON array. Typically fed from a vTextFromFile, vTextFromNet, or vTextFromZip node. |

<details>
<summary>Read the full description</summary>

The vArrayFromXML node works with XML formatted plain-text data.

The XML data is read from a "vTextFromFile", "vTextFromNet", or "vTextFromZip" node. The output from the vArrayFromXML node is a text data type. The XML records are converted on-the-fly and stored in a JSON based array structure. This JSON array formatted data can be navigated and extracted using the Vonk provided "vArray" nodes like the "vArrayGetElement" node.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vArrayFromCSV">vArrayFromCSV</a>
  <a className="node-chip" href="./vArrayFromDataWindow">vArrayFromDataWindow</a>
  <a className="node-chip" href="./vArrayFromJSON">vArrayFromJSON</a>
  <a className="node-chip" href="./vArrayFromLuaTable">vArrayFromLuaTable</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
