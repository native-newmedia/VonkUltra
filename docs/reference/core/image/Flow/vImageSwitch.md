---
sidebar_position: 3
title: vImageSwitch
description: "Switches between Fusion Image objects."
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# vImageSwitch

Switches between Fusion Image objects.

<div className="node-badge-row">
  <span className="node-badge">Core / Image</span>
  <span className="node-badge">Image</span>
</div>

<div className="node-screenshot">
  <img src="/VonkUltra/img/reference/core/image/vImageSwitch.png" alt="vImageSwitch node" />
</div>

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| Which | Integer | `—` | Selects which input (1-based) is passed through to Output. Insert a vNumberAdd (or similar) to shift a 0/1 logic value into this 1+ range if driving it from a comparator. |
| Input1 | DATATYPE | `—` | The first of the switchable inputs. Connect the option that should be output when Which = 1. |
| Show Which Input | Integer | `1.0` | Shows or hides the wire for the Which control in the Flow view. |
| Show Active Input | Integer | `0.0` | When enabled, hides every input wire except the one currently selected by Which. A quick visual way to see which branch is live. |
| InputN | DATATYPE | `—` | Additional switchable inputs. A new input is added each time the last one is connected. Which selects the input passed to Output. |

<details>
<summary>Read the full description</summary>

The "Which" control uses an integer number that starts at 1 and counts upwards to define the input connection port that is passed through to the output connection.

If you are using a logical comparator that works on a false/true based 0-1 number range and want to connect it to a vNumberSwitch node's Which input connection, that works on a 1+ number range, simply insert a vNumberAdd node set to increment the number upwards by 1. The "Show Which Input" checkbox is used to hide the Number datatype based input connection for the Which parameter in the Nodes view. The "Show Active Input" checkbox is used as a visualization and diagnostics mode. When enabled, this control automatically toggles the visibility off for the inactive connection wirelines fed into the switch node. This approach makes it possible to visually see in a quick glance the source comp branch that is selected as the input and used by the Which control. All other inputs will be turned into hidden wireless inputs when not in use.

</details>


## Related Nodes

<div className="node-chip-row">
  <a className="node-chip" href="./vImageHook">vImageHook</a>
  <a className="node-chip" href="./vImageRouter">vImageRouter</a>
  <a className="node-chip" href="./vImageWireless">vImageWireless</a>
</div>

{/*
Rendered from content-pipeline record (reviewed).
*/}
