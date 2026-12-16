---
sidebar_position: 6
title: vJSONMergeAsset
description: "Join asset tables from several inputs into one list."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vJSONMergeAsset

Join asset tables from several inputs into one list.

<div className="node-badge-row">
  <span className="node-badge">Mograph / JSON</span>
  <span className="node-badge">JSON</span>
  <span className="node-badge">Array</span>
  <span className="node-badge">ScriptVal</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/mograph/json/vJSONMergeAsset.png" alt="vJSONMergeAsset node" />
</div>

Collects the assets of all connected inputs into one output list. The Info list shows vertex and face counts per asset.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Which | Integer | `—` | — |
| Input 1 | DATATYPE | `—` | — |
| Display Lines | Integer | `20` | Number of rows shown in the Info list. |
| Info | ScriptVal | `—` | Read-only geometry statistics of the connected assets. |
| Input N | Text | `—` | Asset input N. A new input appears when the last one is connected. Up to 64 inputs. |




{/*
Rendered from content-pipeline record (imported). Some parameter text is pending.
*/}
