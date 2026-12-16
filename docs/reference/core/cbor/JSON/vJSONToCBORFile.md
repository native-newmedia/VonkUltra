---
sidebar_position: 2
title: vJSONToCBORFile
description: "Casts JSON text into a CBOR binary file."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vJSONToCBORFile

Casts JSON text into a CBOR binary file.

<div className="node-badge-row">
  <span className="node-badge">Core / CBOR</span>
  <span className="node-badge">CBOR</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/cbor/vJSONToCBORFile.png" alt="vJSONToCBORFile node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Text | DATATYPE | `—` | JSON text to convert and write out as CBOR. |
| File | Text | `—` | Destination path for the saved `.cbor` file. Hidden until Show Input is enabled. |
| Show Input | Integer | `0.0` | Reveals the File path control so a destination can be chosen or typed. |
| Sort List | Integer | `0.0` | Sorts the entries with table.sort before output. Affects array-style lists only. Object keys keep their order. |



## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vJSONFromCBORFile">vJSONFromCBORFile</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
