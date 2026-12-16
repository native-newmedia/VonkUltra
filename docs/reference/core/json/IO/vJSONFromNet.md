---
sidebar_position: 2
title: vJSONFromNet
description: "Reads a JSON string from a network URL."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vJSONFromNet

Reads a JSON string from a network URL.

<div className="node-badge-row">
  <span className="node-badge">Core / JSON</span>
  <span className="node-badge">JSON</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/json/vJSONFromNet.png" alt="vJSONFromNet node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | Text | `—` | URL of the network JSON resource to fetch. |
| View URL | Float | `—` | Opens Input's URL in the system's default web browser, for a quick sanity check of the source. |
| Show Input | Integer | `0.0` | Reveals the wire for the Input connection in the Flow view. |

<details>
<summary>Read the full description</summary>

The network-based JSON resource downloading functionality provided by this node makes it possible to drive a composite from an external cloud based datasource.

This means IoT (Internet of Things) electronic sensors, sports statistics, financial data, or any other web enabled datasource can be used on-the-fly to supply Text, Number, Matrix, Array, or other values to nodes in the comp.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vJSONFromFile">vJSONFromFile</a>
  <a className="node-chip" href="./vJSONToFile">vJSONToFile</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
