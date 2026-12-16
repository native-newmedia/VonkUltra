---
sidebar_position: 9
title: vNumberOr
description: "Performs a logical OR operation on two numbers."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vNumberOr

Performs a logical OR operation on two numbers.

<div className="node-badge-row">
  <span className="node-badge">Core / Number</span>
  <span className="node-badge">Number</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/number/vNumberOr.png" alt="vNumberOr node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Term 1 | Float | `0` | First value. Process() tests it with `if n1 or n2`, and in Lua every number, including 0, counts as true. |
| Term 2 | Float | `0` | Second value. Output is 1 whenever either Term 1 or Term 2 is a number, including 0. |
| Show Input | Integer | `0.0` | Reveals the wires for the Term 1/Term 2 connections in the Flow view. |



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
