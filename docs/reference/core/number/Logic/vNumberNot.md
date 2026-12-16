---
sidebar_position: 7
title: vNumberNot
description: "Performs a logical NOT operation on a number."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vNumberNot

Performs a logical NOT operation on a number.

<div className="node-badge-row">
  <span className="node-badge">Core / Number</span>
  <span className="node-badge">Number</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/number/vNumberNot.png" alt="vNumberNot node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Term 1 | Float | `0` | Value to invert. Process() tests `not n1`, which is false for every number in Lua, including 0, so the output is always 0. |
| Show Input | Integer | `0.0` | Reveals the wire for the Term 1 connection in the Flow view. |



## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vNumberAnd">vNumberAnd</a>
  <a className="node-chip" href="./vNumberEqual">vNumberEqual</a>
  <a className="node-chip" href="./vNumberGreater">vNumberGreater</a>
  <a className="node-chip" href="./vNumberGreaterEqual">vNumberGreaterEqual</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
