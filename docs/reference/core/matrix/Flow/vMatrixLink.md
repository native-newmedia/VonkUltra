---
sidebar_position: 1
title: vMatrixLink
description: "Links to a matrix."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vMatrixLink

Links to a matrix.

<div className="node-badge-row">
  <span className="node-badge">Core / Matrix</span>
  <span className="node-badge">Matrix</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/matrix/vMatrixLink.png" alt="vMatrixLink node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Input | Image | `—` | Image carrying the matrix data in its metadata. |
| Metadata Key | Text | `—` | Metadata field name the matrix values are stored under. |
| Rows | Float | `—` | Number of rows to reshape the metadata array into. |
| Columns | Float | `—` | Number of columns to reshape the metadata array into. |

<details>
<summary>Read the full description</summary>

This allows you to access a matrix that is stored using image metadata.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vMatrixSwitch">vMatrixSwitch</a>
  <a className="node-chip" href="./vMatrixWireless">vMatrixWireless</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
