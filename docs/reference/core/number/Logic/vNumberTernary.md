---
sidebar_position: 10
title: vNumberTernary
description: "Compare a value and return one of two possible results."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vNumberTernary

Compare a value and return one of two possible results.

<div className="node-badge-row">
  <span className="node-badge">Core / Number</span>
  <span className="node-badge">Number</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/number/vNumberTernary.png" alt="vNumberTernary node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Term 1 | Float | `0` | Condition. It counts as true when it is 1 or greater. Values below 1, including 0 and fractions, count as false. |
| True | Float | `0` | Value output when Term 1 is true. |
| False | Float | `0` | Value output when Term 1 is false. |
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
